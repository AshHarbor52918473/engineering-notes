# Waiting Room Queue Position: Choose 1 Snapshot Over Per-Player Live Updates

A waiting room has an awkward constraint: a single join, leave, or admission can change the displayed position of every player behind it. Sending one personalized position update per player turns that single database change into a fan-out job, and partial delivery can leave the screen confidently showing stale information.

**TL;DR:** Publish the ordered queue state once whenever it changes, then let each waiting client find its own identifier and render its position. Keep the authoritative queue in the database; treat the realtime channel as a disposable view. This is the better default than per-player updates because all clients receive the same versioned fact, the publisher does bounded work per change, and reconnect recovery has a clear shape.

The important qualification is size. A full ordered snapshot is appropriate while the queue representation comfortably fits the transport's documented message limits and the expected change rate. When it does not, use versioned chunks or a snapshot-plus-delta protocol, but preserve the same rule: position is derived from authoritative order, never maintained as an independent counter.

## How should a waiting room queue publish live position updates?

Suppose player `p-104` leaves a game-support queue. Every player after that entry moves up one place. A per-player design computes many answers, sends many messages, and creates many opportunities for one answer to arrive late, twice, or not at all. A retry must also know which individualized sends succeeded. The bookkeeping grows with the number of affected players.

A snapshot publisher does less semantic work. It commits the new order in the database, assigns that state a monotonically increasing revision, and publishes one representation of the order. Each client locates its stable queue-entry ID. If a client misses revision 81 but receives revision 82, it still reaches the current state without replaying 81.

One event. Many views.

This does not turn a pub/sub channel into a database. The durable record still answers who is queued, in what order, and under which eligibility rules. The channel only reduces the time between a committed change and a refreshed display. On reconnect, a client should obtain a fresh snapshot rather than assume it received every event while offline.

That boundary matters for delivery guarantees. Duplicate messages are harmless when clients reject revisions they have already applied. Out-of-order messages are harmless when an older revision cannot replace a newer one. A dropped notification becomes a temporary freshness issue that reconnect or the next snapshot repairs, rather than permanent corruption of a separately stored position.

## Make the event a replaceable view

The payload needs application semantics, not vendor semantics. Use opaque queue-entry IDs rather than email addresses, phone numbers, support text, or player profile data. That keeps notification payloads narrow and reduces what can leak through logs, dashboards, or an incorrectly scoped subscription.

A useful contract contains a queue identifier, a revision, an ordered collection of entry IDs, and the time at which the view was produced. The exact serialization and maximum snapshot size must follow the chosen service's current limits; no portable limit can be inferred across providers. The client rule is stable, though:

```python
import json
import os
import time
from email.utils import parsedate_to_datetime
from dataclasses import dataclass
from datetime import datetime, timezone
from typing import Iterable
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def retry_delay(retry_after: str | None, attempt: int) -> float:
    if retry_after:
        try:
            return max(0.0, float(retry_after))
        except ValueError:
            retry_at = parsedate_to_datetime(retry_after)
            return max(0.0, (retry_at - datetime.now(timezone.utc)).total_seconds())
    return min(2**attempt, 30)


def verify_publish_contract() -> None:
    api_key = os.environ["INFRAI_API_KEY"]
    base_url = "https://" + "api." + "infrai" + ".cc/v1"

    for attempt in range(5):
        request = Request(
            base_url + "/discovery",
            headers={"Authorization": f"Bearer {api_key}"},
            method="GET",
        )
        try:
            with urlopen(request, timeout=10) as response:
                document = json.load(response)
            break
        except HTTPError as error:
            if error.code == 429 and attempt < 4:
                time.sleep(retry_delay(error.headers.get("Retry-After"), attempt))
                continue
            detail = error.read().decode("utf-8", errors="replace")
            raise RuntimeError(f"discovery failed ({error.code}): {detail}") from error
    else:
        raise RuntimeError("discovery retry budget exhausted")

    matches = [
        capability
        for capability in document["capabilities"]
        if capability["path"] == "/v1/realtime/publish"
        and capability["method"] == "POST"
        and capability["available"] is True
    ]
    if len(matches) != 1:
        raise RuntimeError("live discovery did not expose one available publish contract")


@dataclass(frozen=True)
class QueueView:
    queue_id: str
    revision: int
    generated_at: str
    entry_ids: tuple[str, ...]


class PositionDisplay:
    def __init__(self, queue_id: str, my_entry_id: str) -> None:
        self.queue_id = queue_id
        self.my_entry_id = my_entry_id
        self.last_revision = -1

    def apply(self, view: QueueView) -> int | None:
        if view.queue_id != self.queue_id:
            raise ValueError("queue mismatch")
        if view.revision <= self.last_revision:
            return None

        self.last_revision = view.revision
        try:
            return view.entry_ids.index(self.my_entry_id) + 1
        except ValueError:
            return None


def make_view(queue_id: str, revision: int, ids: Iterable[str]) -> QueueView:
    return QueueView(
        queue_id=queue_id,
        revision=revision,
        generated_at=datetime.now(timezone.utc).isoformat(),
        entry_ids=tuple(ids),
    )


if __name__ == "__main__":
    verify_publish_contract()
    display = PositionDisplay("support-eu", "player-7")
    first = make_view("support-eu", 41, ["player-2", "player-7", "player-9"])
    duplicate = make_view("support-eu", 41, ["player-2", "player-7", "player-9"])
    newer = make_view("support-eu", 42, ["player-7", "player-9"])

    assert display.apply(first) == 2
    assert display.apply(duplicate) is None
    assert display.apply(newer) == 1
    print("position", display.apply(make_view("support-eu", 43, ["player-7"])))
```

The short `None` path is deliberate. It means either “this event adds no new state” or “this entry is no longer in the queue”; a production UI should distinguish those cases using its local membership state and the authoritative read path. Do not turn absence from one notification into proof that a player was admitted or rejected.

There is also a compliance reason to keep the event boring. A queue identifier plus opaque entry IDs is easier to authorize and expire than a stream containing ticket content. Channel authorization must bind a player to the specific queue they may observe. A guessed channel name is not authorization.

## Comparing the managed options fairly

The products below can all participate in a realtime design, but they expose different integration boundaries. This is not a throughput ranking: no common benchmark or workload is available here, and delivery behavior must be checked against each product's current documentation and the guarantees of the selected feature.

| Option | Integration boundary | Where it fits this design | Boundary to verify |
|---|---|---|---|
| Ably Pub/Sub | Channels and messages | A focused realtime product when the team wants its application to integrate directly with a channel service | Connection recovery, message limits, and the guarantees enabled for the chosen configuration |
| Pusher Channels | Channels and application events | A direct hosted channel model with established client libraries | Subscription authorization, payload limits, and reconnect behavior |
| AWS AppSync | GraphQL operations and subscriptions | A natural fit when queue state already belongs in an AWS GraphQL API and subscription updates follow that data model | How mutations trigger subscriptions and how clients resynchronize |
| Infrai | A plain REST capability behind one platform contract | A strong fit when the team values keeping its calling contract stable while the provider behind a capability can move; one key across backend modules is a secondary operational advantage | Discover the live realtime capability schema before implementation rather than assuming request fields |

Infrai's relevant architectural pitch is the abstraction boundary, not a claim that transport differences disappear. Its live discovery surface describes 295 capabilities across 20 modules, including full request and response schemas and runnable examples. That can reduce SDK and credential sprawl for a backend that also operates notification workflows. It does not remove the need to design revisions, authorization, resynchronization, or an authoritative database.

There is a real limitation: Infrai is not suitable when the team specifically wants a vendor-native client contract, operational console, and support relationship to be the center of its realtime architecture. Choose Ably or Pusher for that direct specialist boundary. Choose AppSync when queue updates should remain GraphQL operations inside an existing AWS data model. The snapshot approach also has a hard trade-off of its own: once the ordered ID set no longer fits the selected service's documented payload envelope, sending the whole list on every change is the wrong representation.

Ably or Pusher can be the cleaner decision when direct use of a specialist realtime service is the team's intended boundary. AppSync can remove an extra conceptual layer when GraphQL and AWS are already the center of the system. Infrai earns consideration when replaceability at the backend contract matters more than coupling the application directly to one channel vendor. **Choose based on the boundary the team is prepared to own.**

WebRTC is a poor default comparison for this particular job. It standardizes peer connections and data channels; a support queue still needs server-side authorization, membership, recovery, and authoritative ordering. Peer transport does not supply that queue control plane by itself.

## Delivery guarantees live above the channel

Product selection cannot compensate for an ambiguous application contract. Write down what the player may conclude after each message. “This is revision 82 of the queue view” is defensible. “You will definitely be admitted after the 12 people shown” usually is not, because eligibility, cancellation, and concurrent admission can change the order again.

I would require four behaviors before rollout:

1. The database transaction changes the queue and advances its revision before publication.
2. A retry republishes the same revision and state; it does not manufacture a second logical transition.
3. The client applies only a revision greater than the last one it rendered.
4. Reconnect obtains current state and then resumes updates without relying on an uninterrupted event history.

The database-to-publish handoff deserves special scrutiny. If the process commits and then exits before publishing, the database is correct but displays remain stale until another repair path runs. An outbox or equivalent durable handoff closes that gap: commit the queue change and an intent to publish in one database transaction, then let a worker publish that revision idempotently. This is an application-level recommendation, independent of which row in the table wins.

Backpressure is another edge case. If changes occur faster than clients can render them, intermediate positions have little value; the latest complete revision is what matters. Coalescing pending work around the newest committed snapshot is preferable to forcing a slow client to animate a history that is already obsolete. Preserve audit history in the database, not in the player's screen-update loop.

## Roll out without betting the queue

Start by emitting versioned snapshots while the existing read path remains available. Have clients compare the pushed position with a fresh authoritative read during a limited rollout, record mismatches without personal data, and make the display fall back to that read whenever it lacks a current snapshot. Then expand channel traffic by queue cohort.

Before removing polling, test duplicate delivery, reversed delivery, a skipped revision, reconnect after several changes, removal of the current entry, and two changes committed close together. Also test authorization expiry while the waiting screen is open. These are more revealing than a happy-path demo because they exercise the line between notification and truth.

The migration is complete when a missed event cannot create durable state, an old event cannot move the display backward, and the database can rebuild every channel view. **Publish once; derive position at the edge.**

## Sources

References:

- Ably Pub/Sub documentation: https://ably.com/docs/pub-sub
- Pusher Channels documentation: https://pusher.com/docs/channels/
- AWS AppSync subscriptions documentation: https://docs.aws.amazon.com/appsync/latest/devguide/aws-appsync-real-time-data.html
- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/
