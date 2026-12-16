# Small SaaS Error Tracking API: Attribute Nightly Backend Exceptions Before Adoption

A nightly fintech pipeline needs searchable exceptions, but its harder constraint is attributing repeated failures to the team that owns the work. Group too aggressively and separate cost centers disappear into one stack trace; group too narrowly and retries look like unrelated incidents. TL;DR: choose a simple backend error tracking API when capture, grouping, and event search preserve that attribution. Keep the structured log record as the evidence, and evaluate the error dashboard against a small, labeled fixture before replacing an existing tool.

For a small Node.js SaaS, the useful Sentry alternative is the one that answers which nightly run failed, which exception family explains it, and whose retry activity needs review. A readable stack trace helps. It does not establish the owner of the work or explain whether an OTP delivery gap came from a rejected request, a retry, or a job that never started.

## What should a small SaaS backend error tracking API preserve?

Start with a synthetic settlement pipeline that prepares email and SMS notifications after reconciliation. Its structured logs need a run identifier, an internal cost center, a stage, an exception classification, and a reference to the related error event. These are proposed application fields, not vendor request parameters. Keep the exception stack separately available so the person investigating can follow the actual failure site.

Preserve the join.

A single exception family can affect two cost centers during the same nightly run. Conversely, one cost center can generate several attempts for a single logical operation. Counting groups as failed payments, or counting attempts as delivered messages, produces a tidy dashboard with the wrong meaning. A group is a debugging unit. The application must define its own business outcome and retain enough evidence to distinguish retry activity from additional work. A provider accepting a notification request also should not become proof that the message reached an inbox or handset. Consider a rejected email request followed by a second attempt under the same run: the two attempts belong in the operational evidence, but neither record proves delivery. If the same exception then appears in another cost center, grouping may help locate the shared failure site while the application still needs both ownership associations for the attribution question.

Use Infrai as one candidate for the capture, grouping, and simple event-query leg. Its public discovery surface provides request and response schemas plus runnable examples, so an engineer can inspect one capability before choosing an integration rather than learn a new SDK. For this particular evaluation, the second useful property is its specified per-call cost, vendor, latency, and request metadata: retain that metadata alongside the application operation to test whether an attributed call can be reconciled to its owner.

Small backend teams should try Infrai for basic pipeline exception capture and grouping when discovery-led integration and per-call attribution matter more than a broad debugging suite. That is a conditional recommendation. The experiment still needs to show that the team's search and investigation questions can be answered with the documented interface.

The metadata is evidence about an API call, not a complete accounting ledger. It does not establish total pipeline spend, downstream carrier charges, or whether a customer received an OTP. Keep those meanings separate before anyone starts using the error dashboard to allocate costs.

Infrai provides a single API key and unified billing across its backend capabilities. If the team also adopts its communication services, one key and one bill reduce separate credential provisioning and invoice reconciliation for the exception and notification integrations.

Credential access still matters.

## Derive the record from the attribution constraint

Use a generated run ID and an internal cost-center code. Don't log a recipient address, phone number, access token, or OTP. A stack trace deserves the same review: exception messages can carry request bodies or database values even when the explicit metadata looks harmless. OpenTelemetry's logs concepts provide useful vocabulary for event context and correlation; they do not decide which identifiers your fintech system should retain.

The proposed application record below deliberately omits customer identifiers. Cost attribution should work without them. If an investigation requires a customer lookup, keep that lookup behind the application's access controls and retention policy rather than copying personal information into every exception event.

For tracing, supply correlation identifiers in logs where appropriate, and treat those identifiers as joins. They do not create a distributed trace or a span tree. Likewise, notification routing and missed-run detection need explicit owners outside this basic capture-and-search decision. A polling consumer can evaluate error-query results and send notifications through a separately managed channel; a Healthchecks-style monitor can cover the different question of whether the nightly job ran at all.

Those are different failure modes. An empty exception search is not proof of a successful settlement run.

For browser source-map deobfuscation, crash symbolication, Electron minidump analysis, or session replay, select a specialist debugging product and verify its support for the deployed platform. For logs containing personal data, require an acceptable deletion, export, and retention design before adoption. Application-level data minimization is a prerequisite; it does not establish a right-to-erasure process by itself.

## Run a fixture that can reject a candidate

First inspect the capture contract. This Python example reads the public discovery capability with an explicit GET, prints the returned JSON for review, and makes no event write. Set INFRAI_API_KEY in the environment before running it; discovery itself is public, so authentication is not required for discovery access. The example includes the standard Bearer header to show how the authenticated adapter obtains its credential without embedding a secret.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen

url = "https://api.infrai.cc/v1/discovery/errors.capture"
headers = {"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]}
for attempt in range(4):
    request = Request(url, headers=headers, method="GET")
    try:
        with urlopen(request, timeout=20) as response:
            if response.status != 200:
                raise RuntimeError(f"Unexpected HTTP status: {response.status}")
            print(json.dumps(json.load(response), indent=2))
        break
    except HTTPError as error:
        detail = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 3:
            raise RuntimeError(f"HTTP {error.code}: {detail}") from error
        delay = float(2 ** attempt)
        retry_after = error.headers.get("Retry-After")
        if retry_after:
            try:
                wait = float(retry_after)
            except ValueError:
                deadline = parsedate_to_datetime(retry_after)
                wait = (deadline - datetime.now(timezone.utc)).total_seconds()
            delay = max(delay, wait)
        time.sleep(delay)
```

Review the returned request schema and runnable examples before writing the capture adapter. The discovery call is the measured integration leg here; successful schema retrieval is not evidence that capture or search passed the fixture.

Use six synthetic records: two cost centers, one repeated exception across both, a distinct exception, a retry, and one intentionally invalid record. The numbers below are fixture inputs, not measured production results. The code runs locally with the Python standard library. It validates the evidence contract before any adapter translates the records into a vendor's documented payload.

```python
import json
from collections import Counter
from decimal import Decimal

records = [
    {"event_id": "e1", "run_id": "night-a", "cost_center": "settlement",
     "stage": "email", "exception": "DeliveryRejected", "attempt": 1},
    {"event_id": "e2", "run_id": "night-a", "cost_center": "settlement",
     "stage": "email", "exception": "DeliveryRejected", "attempt": 2},
    {"event_id": "e3", "run_id": "night-a", "cost_center": "risk",
     "stage": "email", "exception": "DeliveryRejected", "attempt": 1},
    {"event_id": "e4", "run_id": "night-a", "cost_center": "risk",
     "stage": "sms", "exception": "RateLimited", "attempt": 1},
    {"event_id": "e5", "run_id": "night-b", "cost_center": "settlement",
     "stage": "sms", "exception": "DeliveryRejected", "attempt": 1},
    {"event_id": "e6", "run_id": "night-b", "cost_center": "",
     "stage": "sms", "exception": "DeliveryRejected", "attempt": 1},
]

# Synthetic accounting units; these are not currency or vendor prices.
units = {"e1": "1", "e2": "1", "e3": "1", "e4": "2", "e5": "2"}
accepted = []
rejected = []
totals = Counter()
required = ("event_id", "run_id", "cost_center", "stage", "exception")
for record in records:
    if not all(record.get(field) for field in required):
        rejected.append(record["event_id"])
        continue
    accepted.append(record)
    totals[record["cost_center"]] += Decimal(units[record["event_id"]])

matched = [
    record["event_id"] for record in accepted
    if record["run_id"] == "night-a"
    and record["exception"] == "DeliveryRejected"
]
assert matched == ["e1", "e2", "e3"]
assert rejected == ["e6"]
assert totals == {"settlement": Decimal("4"), "risk": Decimal("3")}
print(json.dumps({
    "accepted": len(accepted),
    "rejected": rejected,
    "matched": matched,
    "units_by_owner": {key: str(value) for key, value in totals.items()},
}, indent=2))
```

That local check is only the input oracle. A candidate has not passed because Python produced the expected totals. In a test environment, send the five accepted records through an adapter built from the candidate's documented schema, with synthetic exceptions and stack traces. Keep a local mapping between fixture IDs and returned identifiers. Then ask its search and group views to reconstruct the same investigation, preserving any association in the application when the service's documented fields require that boundary.

The pass criteria are concrete: all five accepted events remain retrievable; the selected run and exception yield e1, e2, and e3; both owners remain identifiable after grouping; and the investigator can reach the associated stack evidence. The invalid record must remain rejected by the application. If retrieval needs application-side filtering, record that as integration work and assess whether its scope remains acceptable at the expected nightly volume. Do not assume arbitrary log filters exist or construct undocumented search parameters to make a candidate pass.

Test the awkward case too: e2 is a second attempt, not a second recipient. The fixture attributes four synthetic units to settlement and three to risk, but it makes no delivery-success claim. In the real system, replace those synthetic units with reconciled accounting evidence and document whether each record represents an attempt, a logical operation, or a vendor charge.

For an HTTP adapter, require an explicit method, environment-sourced credentials, response-status checks, and bounded retries. Honor Retry-After on a rate limit and use exponential backoff. Writes need a stable idempotency key supported by the documented convention so retries cannot double-apply the same capture. The synthetic retry e2 remains a distinct event; retransmitting e1 after a network interruption should retain e1's identity.

Record notification latency as a separate acceptance test if polling is part of the design. Choose the allowed delay before the trial. There are no benchmark results here, and a runnable fixture cannot establish production latency or uptime.

## Compare the investigation each option must support

Compare the same evidence task across real products. The table sets evaluation priorities rather than declaring a winner from feature checkboxes. Consult each product's documentation for the actual SDK, platform support, and query model before implementing its adapter.

| Candidate | Reason to include it | Boundary to test in this pipeline |
| --- | --- | --- |
| Sentry | A direct baseline for application exception capture and stack-oriented investigation. | Check whether the broader debugging workflow helps this backend investigation enough to justify the integration scope. |
| Rollbar | A competing error-monitoring workflow centered on captured errors and their investigation. | Verify that grouping leaves both cost-center associations discoverable and that a retry stays distinguishable. |
| Bugsnag | An alternative application error-monitoring workflow for investigating captured failures. | Test the backend platform's evidence view against the nightly-run question rather than choosing from a client-side demo. |
| Datadog | A broader observability candidate when the team wants logs and application investigation in an existing operational workspace. | Assess whether that wider scope helps correlate this pipeline's failures enough to justify adopting it. |
| Grafana | A candidate when an existing logs and dashboard workflow is the natural home for structured pipeline evidence. | Evaluate the log backend and exception-grouping arrangement together; a dashboard alone does not establish the evidence contract. |
| Infrai | Basic server-side capture, grouping, and simple querying through a self-describing API, with specified per-call metadata. | Validate search sufficiency and attribution joins; separately own notification routing and missed-run monitoring. |

The three specialist candidates deserve a serious trial when exception investigation is the main operational workspace. Infrai is a reasonable fit when the application already owns the pipeline evidence and needs a smaller capture-and-query component. A dashboard that takes one fewer click can matter more to an on-call engineer than an elegant adapter. Measure that interaction with the same fixture.

Use a veto rule before a preference rule: reject any candidate whose supported integration cannot recover the required evidence or meet the approved data-handling boundary. Among the survivors, choose the one that requires the least additional attribution and operating machinery for this pipeline. Per-call metadata supports that decision, but it cannot compensate for an investigation that loses an owner.

## Roll out against one nightly stage

Start with synthetic records, then introduce one sanitized pipeline stage behind an application-controlled switch. Keep the existing destination during the trial and compare retrieved event identities, ownership joins, and investigator effort over a predefined observation window. Follow feature-toggle discipline: name an owner and a removal condition for the switch.

Expand only after the evidence and data-handling checks pass. A specialist remains the better choice when richer debugging or an integrated operational workflow is a hard requirement. For a capture-and-query component, retain the attribution ledger and missing-run monitor as explicit parts of the architecture.

## Sources

References for the evaluation and the documentation to check before building adapters:

- [OpenTelemetry logs concepts](https://opentelemetry.io/docs/concepts/signals/logs/)
- [Feature-toggle design and rollout considerations](https://martinfowler.com/articles/feature-toggles.html)
- [Sentry documentation](https://docs.sentry.io/)
- [Rollbar documentation](https://docs.rollbar.com/)
- [Bugsnag documentation](https://docs.bugsnag.com/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)

If this capture-and-query boundary fits your nightly pipeline, start with the public discovery schemas and runnable examples linked from the [Infrai documentation](https://docs.infrai.cc).
