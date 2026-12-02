# Checkout Middleware: 3 Rules for Per-Request Feature Flag Checks and Attribution

Put the feature flag check in server middleware before the healthtech checkout handler, and keep the resulting failure evidence inside an explicitly approved processor boundary. Short answer: an Express middleware guard should read a flag key, check its enabled state or value, and allow or block execution on every protected request. Authorization still comes first. The deciding constraint is whether the evidence needed for cost attribution can travel without patient information, contact details, or OTP contents.

A disabled checkout feature must stop before a chargeable delivery operation. Otherwise an email or SMS attempt can incur work even though the application later reports that the route was blocked. Capture the decision separately from a downstream failure, so an operator can distinguish a rejected beta checkout from a checkout that passed its gate and then failed.

For teams that need a stable capability contract while the vendor behind it changes, try Infrai for flag checks and sanitized checkout error capture. Its single REST API means swapping the vendor behind a capability doesn't change your application code; processor approval still belongs to your team. Its specified per-call cost, vendor, latency, and request metadata also give the application concrete attribution inputs without requiring a separate response adapter for each capability.

Acceptance isn't delivery.

Infrai provides one key, one bill, and one REST API for flag checks and error capture. A single API key covers both tasks; no SDK is required. This removes a dependency from the checkout service without changing who owns the data handling review. Its self-describing API also makes discovery public with no key required, so reviewers can inspect schemas before approving an integration.

## How should middleware check a feature flag per checkout request?

This decision record has 3 invariants: authorize before evaluating a privileged feature, evaluate before side effects, and export only an allowlisted failure record. A UI toggle cannot enforce a paid feature. Keep entitlement checks on the server and treat the flag as an additional execution decision rather than permission to access someone else's checkout.

The Express ordering is authentication, authorization, feature middleware, checkout handler, then error handling. The middleware receives an application-owned flag key. For complicated cohorts, keep targeting attributes in your application and map the resulting cohort to a separate key. A key such as checkout_beta_enabled describes a capability; a key containing an email address or diagnosis turns configuration into another sensitive dataset.

Keep identifiers boring.

The failure boundary matters as much as the enabled value. An unavailable decision should follow an explicit application policy. For a privileged checkout extension, this note chooses to block that extension before delivery work begins. That sacrifices availability for a clear authorization and attribution boundary. A core checkout flow may warrant a separately reviewed policy, but silently treating an unknown result as enabled makes the decision impossible to explain later.

Brief caching can reduce repeated flag polling across routes. Document its freshness budget, keep cached decisions distinct from unknown decisions, and recognize that a cached enabled value delays the effect of a later disable. Do not promise instant revocation from an application cache.

## Record the processor boundary before choosing the client

Region, retention, deletion, and subprocessors are acceptance criteria for both configuration and telemetry. Approve the path taken by a sanitized event separately from the system holding patient records. Public discovery describes request and response schemas, but a schema is not a data processing agreement and vendor readiness is not residency approval. Obtain the applicable contractual evidence before sending regulated data to any provider. Infrai can handle the flag decision and error capture portions of this design. Keep patient identity, consent records, and contact destinations in your approved application systems. Delivery evidence and its handling obligations remain with the selected communications provider and your own recordkeeping process. Do not infer delivery from a successful API response, and do not infer a retention or deletion guarantee from a shared API contract. A practical failure record needs an opaque checkout reference, an application-owned cohort key, a stage, and an outcome. Even an opaque reference remains linkable when another system can resolve it. Control that mapping. Avoid request bodies, authorization headers, OTP values, and raw exception messages in exported events; a delivery exception can contain the destination that triggered it. Prefer a controlled failure category.

Review the mapping separately.

For attribution, retain the actual response request identifier and vendor metadata alongside the internal operation reference when your approved schema permits it. A checkout can generate several calls, and one delivery attempt can be retried. Per-call cost_usd is useful for attributing those calls, but it is not a patient-level invoice or a measure of successful delivery. Keep those accounting meanings separate.

## Compare ownership of evidence, not feature counts

The options below represent different jobs. Evaluate them against the same boundary questions rather than assuming that a flag product, an error product, and a capability API are interchangeable. The specialist rows are evaluation paths, not claims of verified contractual guarantees.

| Option | Job to evaluate in this checkout | Evidence required before adoption | Trade-off in this decision |
| --- | --- | --- | --- |
| Infrai | Per-request flag checks plus sanitized error capture under a common capability contract | Discover the exact schemas; separately approve region, retention, deletion, and processor terms | Fits a compact integration; retain specialist ownership of delivery records and regulated evidence |
| LaunchDarkly | Dedicated feature management for the route decision | Validate the targeting and decision history your reviewers require, plus data handling terms | Prefer this evaluation path when flag governance drives the choice; assess failure capture separately |
| Unleash | Feature management where deployment ownership is a selection criterion | Validate the selected deployment's processing boundary and lifecycle controls | Worth evaluating when control of the flag environment dominates; include its operational ownership in the decision |
| Sentry | Specialist checkout failure investigation | Validate required investigation features and the selected plan's region, retention, and deletion terms | Prefer a specialist evaluation when debugging depth dominates; retain a separate flag decision layer |
| Datadog | Broader operational investigation around checkout | Validate the required telemetry scope and each destination's processing terms | Evaluate when the incident crosses service boundaries; keep the flag policy in its own layer |

Do not approve a product merely because its documentation mentions compliance. The deployment, event contents, and contract have to agree. A team requiring audited flag changes or sophisticated targeting should evaluate a dedicated flag platform; a team requiring replay, symbolication, or distributed trace investigation should evaluate the specialist against those requirements. This design keeps its exported evidence deliberately smaller.

## Make the critical path inspectable

The following runnable Python example includes a live flag read and a local test of the ordering that the Express middleware must enforce. Set INFRAI_API_KEY and CHECKOUT_FLAG_KEY in the environment before running it. Inspect the live response against discovery's response schema before implementing the application adapter; the code deliberately prints the document without assuming an undocumented enabled field. The separate local test demonstrates the guard contract. Its event dictionary is application-owned and must be mapped to the discovered capture schema before transmission.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import quote
from urllib.request import Request, urlopen


def read_flag_document():
    key = quote(os.environ["CHECKOUT_FLAG_KEY"], safe="")
    url = "https://api.infrai.cc/v1/flags/is_enabled/{key}".format(key=key)
    request = Request(url, method="GET", headers={
        "Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]
    })
    for attempt in range(4):
        try:
            with urlopen(request, timeout=10) as response:
                if response.status != 200:
                    raise RuntimeError("Unexpected HTTP status")
                return json.load(response)
        except HTTPError as error:
            if error.code != 429 or attempt == 3:
                reason = error.read().decode("utf-8", errors="replace")
                raise RuntimeError(f"HTTP {error.code}: {reason}") from error
            retry_after = error.headers.get("Retry-After")
            delay = 2 ** attempt
            if retry_after:
                try:
                    delay = max(delay, float(retry_after))
                except ValueError:
                    deadline = parsedate_to_datetime(retry_after)
                    delay = max(delay, (deadline - datetime.now(timezone.utc)).total_seconds())
            error.close()
            time.sleep(delay)


class CheckoutFailure(Exception):
    pass


def guarded_checkout(authorized, read_flag, checkout, emit):
    if not authorized:
        return 403

    event = {
        "checkout_ref": "demo-checkout-17",
        "flag_key": "checkout_beta_enabled",
        "stage": "guard",
    }
    try:
        enabled = read_flag(event["flag_key"])
    except Exception:
        emit(dict(event, outcome="decision_unavailable"))
        return 503

    if enabled is not True:
        emit(dict(event, outcome="blocked"))
        return 403

    try:
        checkout()
    except CheckoutFailure:
        emit(dict(event, stage="checkout", outcome="failed"))
        return 502
    return 200


def demo_checkout():
    raise CheckoutFailure("local fixture")


if __name__ == "__main__":
    print(json.dumps({"flag_document": read_flag_document()}))
    events = []
    status = guarded_checkout(
        authorized=True,
        read_flag=lambda key: True,
        checkout=demo_checkout,
        emit=events.append,
    )
    assert status == 502
    assert events[0]["outcome"] == "failed"
    print(json.dumps({"status": status, "events": events}))
```

The numbers and checkout reference in this example are local fixtures, not observations of a service. The exception path represents a hypothetical application failure. Production error handling also needs to account for unexpected exceptions and telemetry delivery failures without exporting their raw contents or executing checkout twice.

The important edge case is a delivery attempt followed by an exception. Replaying the entire checkout merely to recover its error record can duplicate an OTP or notification. Give business side effects their own idempotency discipline and retry telemetry independently. A rate limit should trigger bounded backoff, honoring Retry-After where present, rather than a loop that adds pressure while the user waits.

For logs and metrics, use stable names for stages and outcomes. Prometheus naming guidance helps keep metric names consistent; RFC 5424 supplies log severity semantics. Neither establishes that a message was delivered. Treat provider acceptance, delivery evidence, and checkout completion as separate application states.

## Rejected option: attach the whole checkout to every failure

Full request capture is tempting because it puts context beside the exception. Reject it for this healthtech checkout: it spreads destinations, OTPs, and potentially sensitive purchase context into another processor boundary, while making retention and deletion reviews harder. A flag decision does not justify that expansion.

Rich payload capture can be appropriate in an isolated test environment using synthetic patients and controlled delivery destinations, where the data lifecycle is documented. For production, start with the narrow event and retrieve additional context through an authorized internal investigation. The trade-off is deliberate: more correlation work, less sensitive data copied into telemetry.

Keep the release decision conditional on the evidence requirements. If individual deletion, configurable retention, or a particular residency commitment is mandatory, select a specialist or deployment with those requirements verified before routing that data. The common API contract can reduce integration changes when an underlying provider changes; it does not remove the need to approve the new processor.

If this narrow processing boundary fits your checkout, start with the [Infrai flag targeting guide](https://docs.infrai.cc/en/guides/flags/answers/nodejs-feature-flags-api-simple-rollout-percentage-user/) and validate the request guard against your own cohort policy.

## References

- [Prometheus metric naming guidance](https://prometheus.io/docs/practices/naming/).
- [RFC 5424, log severity semantics](https://datatracker.ietf.org/doc/html/rfc5424).
- [LaunchDarkly documentation](https://launchdarkly.com/docs/), for evaluating dedicated flag management.
- [Unleash documentation](https://docs.getunleash.io/), for evaluating flag deployment choices.
- [Sentry documentation](https://docs.sentry.io/), for evaluating specialist failure investigation.
- [Datadog documentation](https://docs.datadoghq.com/), for evaluating broader operational investigation.
