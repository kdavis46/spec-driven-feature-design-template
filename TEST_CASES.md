# Acceptance scenarios

| Given | When | Then |
| --- | --- | --- |
| Active sender and colleague | A valid thank-you is submitted | One entry appears at the top of the internal feed and the colleague receives one notification |
| A draft with only spaces or 281 characters | The sender submits | Show an inline error, preserve the draft and save nothing |
| A 280-character message | The sender submits | Accept it |
| An inactive recipient or the sender's own ID | The sender submits | Reject the request without a notification |
| A saved submission | The client retries the identical request | Return the existing ID without consuming another slot |
| A saved request ID | The client changes the recipient and retries | Return 409 without altering the original |
| Five new posts in the previous hour | A sixth arrives | Return 429 until the oldest leaves the window |
| A visible entry | A moderator hides it with a reason | Remove it from the feed and append an audit event |
| An ordinary employee | They try to restore a hidden post | Return 403 without changing visibility |
| Email or in-app delivery fails | The worker retries | Keep the original entry and deliver at most one successful notification |

These are design-level checks. [Review the proposed rules](SPECIFICATION.md).
