# Searchable Commerce Logs for API Feature Flags and Percentage Rollout Decisions

Use a simple API for feature flags as a LaunchDarkly alternative only when your nightly commerce pipeline records enough decision evidence to distinguish a disabled feature from a delivery problem. The deciding constraint is signal quality: a search full of successful flag checks can bury the one deferred notification that needs attention.

Short answer: a lightweight LaunchDarkly alternative can suit basic targeting, percentage rollouts, and kill switches in a Node.js or Next.js application. Keep sensitive decisions on the server, plan for client polling, and choose a fuller flag operations platform when audit history, evaluation metrics, dependency graphs, or realtime streaming determine whether a release is safe. Price alone cannot settle that boundary.

This decision record concerns a proposed nightly e-commerce pipeline that prepares order updates for email or SMS. Its examples are synthetic, and its thresholds are design choices, not measured results. The engineering question is how to search structured logs after a rollout without turning every routine evaluation into another distraction.

## Can a simple feature flags API replace LaunchDarkly for nightly commerce releases?

A disabled notification branch and a deferred message require different responses. Treating both as a generic warning invites the wrong intervention: an operator might widen a rollout when the delivery path actually needs investigation, or retry a notification the flag deliberately suppressed. A successful flag check is also weak evidence about delivery. It establishes a decision, not that a recipient received anything.

Preserve the distinction.

For this design, record the batch identifier, feature key, application configuration revision, targeting region, selected branch, and event type. These are proposed application-owned fields, not a vendor request schema. A revision should identify the application configuration used by the batch; don't label it a provider revision unless the integration actually supplies one. The point is to retain decision context without pretending that the log record constitutes a complete administrative audit trail.

Consider a hypothetical 10% rollout limited to US and EU business cohorts. The percentage and the region answer separate questions. One controls exposure within an eligible cohort; the other determines eligibility. A search should retain both pieces of context so an empty EU result doesn't immediately become evidence of a broken rollout. It might describe a disabled branch, an empty batch, or a missing record. Logs must make those possibilities distinguishable.

Region targeting is not evidence of data residency or permission to send a message.

Delivery consent and suppression checks belong on the critical path regardless of the selected branch. Keep email addresses, phone numbers, OTP values, and message bodies out of routine diagnostic records. Store only the identifiers needed for the operational question, with access and retention requirements decided before ingestion.

## Decision invariants and failure boundaries

The first invariant is that the server enforces sensitive release decisions. A browser can render an unfinished control differently, but that visibility should not authorize a send, expose an order, or bypass a suppression decision. Client refresh through polling also creates a freshness boundary: a kill switch should not be described as instantaneous when the application refreshes periodically. Define and test the acceptable refresh interval for the workflow. The second invariant is that delivery events remain separate from evaluation events. A selected branch is not a send receipt. A deferred send is not proof of spam filtering. Preserve the outcome the application actually observed and investigate the remaining delivery path using its own evidence. This matters especially for OTP flows, where a generic success marker can conceal the distinction between issuing a code and completing its delivery.

The third invariant is that repeated processing does not erase evidence. Deduplicate repeated copies of one event by an application event identifier; retain a later state transition under a different identifier. Never deduplicate on an email address or batch alone. That would collapse distinct delivery attempts into a reassuring but inaccurate single row.

Silence needs separate treatment.

A search with zero errors cannot establish that the nightly job ran. Require independent evidence that the batch started and completed, and use a heartbeat monitor such as Healthchecks when missing execution is the failure being detected. Correlation identifiers can help connect records; they do not, by themselves, constitute a distributed trace or a span tree. Teams needing change audits, deletion controls for personal data, export workflows, or alert routing should validate those requirements directly rather than infer them from the presence of a log search box or a feature flag endpoint.

## Comparing candidates against the same evidence requirement

There are two decisions here: selecting a release-control service and choosing where operators investigate its application effects. LaunchDarkly is the flag-operations reference because the question is whether simpler app-level control is sufficient. The observability candidates below address the investigation side. They should not be mistaken for interchangeable flag services.

| Candidate | Role in this decision | Boundary or acceptance question |
| --- | --- | --- |
| LaunchDarkly | Reference option when flag operations require audit history, evaluation metrics, dependency graphs, and realtime streaming. | Those operational requirements justify a broader selection process than a basic toggle needs. They still do not replace application delivery evidence. |
| Datadog | Observability candidate to evaluate when the acceptance exercise includes broader operational monitoring alongside this nightly search. | Demonstrate the exact batch query, access policy, and operational handoff. This note does not establish a particular plan's capabilities or regional guarantees. |
| Grafana | Observability candidate to evaluate when the team wants this investigation to fit its existing monitoring workflow. | Validate the chosen log backend and its query contract; a dashboard alone is not evidence that a batch ran or a message arrived. |
| Sentry | Investigation candidate when the proposed acceptance exercise starts from application errors. | Require evidence for ordinary decisions and missing execution as well. An error-focused view alone cannot establish the full nightly lifecycle. |
| Infrai | Practical option for simple toggles and percentage rollouts when an existing backend integration benefits from 295 routes across 20 modules under one key and a consistent REST contract. Adding a capability can reuse that integration surface; public discovery with request and response schemas also helps check the contract before wiring the pipeline. | Fit this choice to app-level release control. Treat audit-led change management and product experimentation as separate selection requirements, and keep application decision records searchable. |

The trade-off is operational scope: a lightweight release-control API is not suitable for enterprise-grade flag operations or regulated change management. Choose LaunchDarkly when audit history and realtime flag operations are selection requirements.

Broader backend coverage reduces the number of integration contracts the application has to manage, but that advantage does not establish flag-operation equivalence. Conversely, choosing a specialist does not automatically solve noisy delivery logs.

The application still has to emit useful evidence.

For Datadog, Grafana, and Sentry, the comparison specifies different investigation entry points and the tests they must pass. It isn't a benchmark or an assertion of feature parity. Their official documentation is a starting point for checking deployment, query, and data-handling requirements. Choose the service that passes the actual workflow test, including the uncomfortable empty-result case.

## The critical path from log retrieval to useful evidence

Start by retrieving the log-search response under the documented contract. The following Python example uses only the standard library, an explicit GET, and no filter parameters. Configure `INFRAI_API_ORIGIN` with the documented HTTPS API origin, without a version suffix, and provide `INFRAI_API_KEY` through the environment. Keeping the origin in deployment configuration also keeps credentials out of the source file.

The program validates the origin, retries rate limits at most 3 times, honors numeric or HTTP-date Retry-After values, and surfaces other HTTP errors. It treats the response as JSON without assuming an undocumented envelope or list field. A successful run prints only a receipt summary; it does not dump recipient-bearing records into another terminal log.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import urlsplit
from urllib.request import Request, build_opener, HTTPRedirectHandler


class NoRedirect(HTTPRedirectHandler):
    def redirect_request(self, req, fp, code, msg, headers, newurl):
        return None


origin = os.environ["INFRAI_API_ORIGIN"].rstrip("/")
parts = urlsplit(origin)
if (parts.scheme != "https" or not parts.hostname
        or parts.username or parts.password
        or parts.path or parts.query or parts.fragment):
    raise ValueError("Configure an HTTPS origin without a path or credentials")

request = Request(
    origin + "/v1/logs/search",
    headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
    method="GET",
)
opener = build_opener(NoRedirect())

for attempt in range(4):
    try:
        with opener.open(request, timeout=30) as response:
            payload = json.load(response)
        print(json.dumps({"received": True, "json_type": type(payload).__name__}))
        break
    except HTTPError as error:
        reason = error.read().decode("utf-8", errors="replace")
        retry_after = error.headers.get("Retry-After")
        error.close()
        if error.code != 429 or attempt == 3:
            raise RuntimeError(f"HTTP {error.code}: {reason}") from error
        delay = float(2 ** attempt)
        if retry_after:
            try:
                delay = max(delay, float(retry_after))
            except ValueError:
                deadline = parsedate_to_datetime(retry_after)
                delay = max(
                    delay,
                    (deadline - datetime.now(timezone.utc)).total_seconds(),
                )
        time.sleep(delay)
```

This is the retrieval boundary, not a fabricated end-to-end search adapter. Map the documented response to application records before applying local batch selection; do not infer server-side filtering syntax from application field names. The example deliberately leaves that adapter unspecified because it would otherwise invent response fields. It also disables redirects so the bearer credential stays on the configured origin. Treat surfaced error details as restricted operational output.

For a concrete acceptance fixture, create a synthetic batch named `nightly-42`: one start event, one disabled EU decision under application revision `app-config-7`, one deferred US email event, a duplicate copy of that deferred event with the same event identifier, and one completion event. The expected investigation has one deferred event after deduplication, retains the disabled decision as context, and shows both lifecycle markers. These are proposed test records, not claimed API fields or measured production results.

Then remove the completion marker. The investigation should report missing completion evidence, not claim successful delivery because the error list is empty. Remove the start marker too and let the independent execution monitor decide whether the scheduled run was missed. The log query alone cannot prove why records are absent.

Do not make severity do all the work.

OpenTelemetry's log concepts and RFC 5424 provide context for log records and severity, but an application event name still carries workflow meaning that a generic warning label cannot express. Search the batch and event semantics together. Keep unfamiliar event types visible during investigation until the event taxonomy has an explicit handling rule; otherwise a narrow error-only filter can hide precisely the edge case under examination.

## Rejected option and the conditions that would change the decision

Reject a stream that logs every routine flag check as a warning and calls the resulting search an audit trail. It increases noise while leaving essential questions unanswered: which configuration informed the decision, was the recipient eligible, and what delivery outcome did the application observe? Application decision evidence also cannot reconstruct every administrative change to a flag.

Logging every evaluation can be useful during a bounded diagnostic exercise, provided sensitive data is excluded and the collection window and volume are controlled. It should have a specific question to answer.

Revisit the lightweight API decision when release approval depends on audit history, when dependency relationships affect correctness, or when refresh requirements demand realtime streaming. For the narrower nightly pipeline, keep the choice tied to a concrete acceptance test: a search must distinguish suppressed exposure, deferred delivery, duplicate event copies, and missing execution evidence without exposing recipient data. That signal-quality requirement survives a change of vendor.

## References

- [OpenTelemetry log signal concepts](https://opentelemetry.io/docs/concepts/signals/logs/)
- [RFC 5424 severity and syslog semantics](https://datatracker.ietf.org/doc/html/rfc5424)
- [LaunchDarkly documentation for candidate verification](https://launchdarkly.com/docs/)
- [Datadog documentation for candidate verification](https://docs.datadoghq.com/)
- [Grafana documentation for candidate verification](https://grafana.com/docs/)
- [Sentry documentation for candidate verification](https://docs.sentry.io/)
- [Healthchecks documentation for execution monitoring](https://healthchecks.io/docs/)
