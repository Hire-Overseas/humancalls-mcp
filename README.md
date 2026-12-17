# HumanCalls

A person phones a US or Canadian business for you and reports back what was said.

HumanCalls connects Claude, ChatGPT, Cursor and other MCP clients to [HumanCalls](https://humancalls.ai). Your assistant describes the call, a person places it, and a reviewed summary comes back. Callers introduce themselves, say who they are calling for, and say the call is recorded.

**Server URL:** `https://humancalls.ai/mcp` (Streamable HTTP, OAuth 2.1 with PKCE)

Ask things like:

- "Call Harbor Supply at (512) 555-0142 and ask if SKU 7712 is in stock and what 40 units cost. Information only."
- "Call Lakeside Hardware and ask if they are open on Friday and whether they cut keys in store."
- "How did that call go?"

## Connecting

Install HumanCalls from the Claude directory, or add `https://humancalls.ai/mcp` as a remote MCP server in Claude, ChatGPT, Cursor, or any MCP client that supports Streamable HTTP with OAuth.

When prompted, sign in with your email and the six-digit verification code, then approve access. A first sign-in creates a workspace with 10 free minutes once you verify your email.

Step-by-step guides for every client stay current on the [Connect page](https://humancalls.ai/connect).

## Tools

| Tool | What it does | Changes anything |
| --- | --- | --- |
| `request_call` | Creates the call: the business, number, goal and the answers to bring back. Returns a call id at once. The call happens later. | Yes: a real call is placed |
| `get_call` | Status and, once finished, the summary, typed answers, cost, and links to the recording and transcript. | No |
| `list_calls` | Recent calls. | No |
| `cancel_call` | Cancels a call that is still queued or assigned, before anyone dials. | Yes |
| `answer_question` | Replies when the caller asks a question before dialing. | Yes |
| `add_details` | Appends a note before the first dial. | Yes |
| `update_call` | Changes the request before the first dial: replaces the goal, context, answers to bring back, or `max_minutes`. Same call, re-checked automatically. | Yes |
| `get_account` | Remaining credit and minutes. | No |

In ChatGPT and Claude, a finished call shows as a card with status, summary, answers and cost. Results are read with `get_call` when you ask. Recordings and transcripts can arrive a little after the call finishes, so ask again if those links are missing.

## How a call runs

Calls go to businesses in the United States and Canada, between 8am and 9pm in the business's local time. A result can take a few minutes, or arrive the next business morning if the business is closed.

These calls are not accepted: sales calls, debt collection, political calls, cold calls to consumers, sensitive healthcare workflows, and anything deceptive. Leave passwords, verification codes, full card numbers and Social Security numbers out of a request.

## Pricing

Calls cost $1 per connected minute, rounded up to the next minute, and $0 if nobody answers or the request is declined or canceled. A new workspace gets 10 free minutes once the owner verifies their email. You buy more credit on your dashboard. The assistant can read the balance with `get_account`.

## Links

- [HumanCalls](https://humancalls.ai)
- [API docs](https://humancalls.ai/docs)
- [Connect a chat app](https://humancalls.ai/connect)
- [Pricing](https://humancalls.ai/pricing)
- [Trust and process](https://humancalls.ai/trust)
- [Privacy policy](https://humancalls.ai/privacy)
- [Terms](https://humancalls.ai/terms)

Questions: support@humancalls.ai

## License

MIT, for the files in this repository. The service is operated by Hire Overseas.
