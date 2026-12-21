# Employee recognition | Feature design

**[Karl Davis · All 10 projects](https://github.com/kdavis46/karithru-agentic-system/tree/main/portfolio)**  
[Ellie Receptionist](https://github.com/kdavis46/karithru-agentic-system/tree/main/portfolio/ellie) · [AI Research Workflow](https://github.com/kdavis46/karithru-agentic-system/tree/main/portfolio/research) · [n8n Waitlist](https://github.com/kdavis46/karithru-agentic-system/tree/main/portfolio/waitlist) · [Zayis Business Tools](https://github.com/kdavis46/karithru-agentic-system/tree/main/portfolio/zayis)

A team asked for a way to thank colleagues. The hardest design choice is deciding when a message can be shared, who can remove it and what happens if the sender retries.

[Read the specification](SPECIFICATION.md) · [Walk through acceptance tests](TEST_CASES.md)

## Example

An employee thanks a colleague for covering a shift. The first submission creates a feed entry and one notification. If the connection drops, a retry with the same request ID returns the original record. If a moderator later hides it, the public feed drops the entry and the audit record retains the reason.

## Scope

This AI-assisted design exercise translates a short business request into proposed product rules, an API contract and behavior tests. Implementation and automated test execution remain future work.
