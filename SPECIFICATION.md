# Recognition feature specification

## Outcome

Employees can thank a colleague through an internal feed. Managers can review reported messages without silently rewriting what an employee said.

## Proposed release rules

1. Identify the sender from the authenticated session. Only active employees can send or receive recognition. Block self-recognition.
2. Trim the message and require 1–280 Unicode code points. Display it as plain text. Preserve the draft when validation fails.
3. Accept at most five new messages per sender in a rolling hour. Check successful retries before counting a new request.
4. Save the entry and a pending notification in one transaction. Show visible entries newest first, using ID to break timestamp ties. Deliver the notification once per entry.
5. A moderator can hide or restore an entry with a reason. Log the actor, action, record ID and timestamp. Restrict the audit view to authorized reviewers.

## Proposed contract

| Request | Response |
| --- | --- |
| POST /kudos with recipient, message and request ID | 201 on creation, 200 on identical replay, 409 on conflicting replay |
| GET /kudos with cursor | 200 with visible entries and the next cursor |
| POST /kudos/{id}/moderation with action and reason | 200 with updated state, 403 for unauthorized callers |

Reject missing sessions with 401, invalid submissions with 422 and rate-limit excess with 429. Enforce a unique sender/request ID pair in storage. Keep notification delivery state separate from message visibility.

## Pilot review

Track unique senders, delivery failures, duplicate notifications and moderation volume. Confirm the cap and audit retention period with HR before launch.
