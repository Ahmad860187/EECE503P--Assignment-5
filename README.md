# Clean Break MCP toolkit

An MCP server with three tools (quote, book, plan) for a small moving company, and a terminal agent that uses
them. Built with FastMCP and the OpenAI Agents SDK, running on Gemini.

Demo video: https://youtu.be/mfit_MxLx4Y

Clean Break is the small Beirut moving company from my [chat assistant](https://github.com/Ahmad860187/clean-break-chat-assistant) and [ReAct agent](https://github.com/Ahmad860187/clean-break-react-agent). It handles the practical
side of a breakup: moving out, swapping belongings with the ex, storing the sentimental stuff and cleaning the
flat after. Here I turned the pricing and booking part into an MCP server with three tools, and
connected it to an agent built with the OpenAI Agents SDK.

## The three tools

- `get_quote` is the data tool. It prices one job from the price list, adds 50% if the date is less than 48
  hours away and gives the 30% deposit. It only reads, it never saves anything.
- `create_booking_request` is the action tool. It saves a booking request to `data/bookings.jsonl` and gives
  it an id like CB-0001. It's a request and not a confirmed booking, because the team still calls the customer.
  Before saving, it checks the date, the services and the total against the price list, so it can't save a
  Sunday or a $220 job for $1.
- `plan_clean_break` is the orchestration tool. It takes everything the customer wants, prices each job with
  `get_quote`, adds it up and sends one booking request with `create_booking_request`. If one job can't be
  priced, nothing gets booked.

The date and price rules live in two small helper functions, `check_day` and `price_job`, that `get_quote` and
`create_booking_request` both use. They aren't tools, so the server still has exactly three.

There is also a resource, `cleanbreak://price-list`, with the prices and the rules. The agent reads it when it
starts and puts it in its instructions.

When something is wrong, the tools give a clear error instead of failing silently:

| Tool | Errors |
|---|---|
| get_quote | wrong option (it lists the right ones), a Sunday, a date in the past, an area outside Beirut and Metn |
| create_booking_request | no name, phone or email not valid, a past date or a Sunday, a wrong option, a total that doesn't match the price list, the same request twice, the day already has 2 jobs |
| plan_clean_break | passes on the error of the job that failed and books nothing |

## Setup

I used Python 3.13. It needs 3.12 or newer: on 3.11, pydantic rejects the `typing.TypedDict` used in `server.py`.

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

On Mac or Linux, activate with `source .venv/bin/activate` instead.

The agent runs on Gemini, not on an OpenAI model. Gemini has an OpenAI-compatible endpoint, so the Agents SDK
can use it through `OpenAIChatCompletionsModel`. Copy `.env.example` to `.env` and put your key in it. A free
key from Google AI Studio is enough. Tracing is turned off because it tries to send the traces to OpenAI.

The default model is `gemini-3.1-flash-lite`. If it's busy or out of free quota, the agent tries
`gemini-3.5-flash` and then `gemini-flash-lite-latest`. You can pick another one with `GEMINI_MODEL` in `.env`.
The agent doesn't stream, because with Gemini two tool calls in the same streamed answer get merged into one
broken call.

## Running it

```
python agent.py
```

This starts the MCP server as a subprocess (stdio), lists its tools and opens a chat in the terminal. Every
tool call is printed so you can follow the round trip:

- `[agent -> MCP]` is the call the agent sends
- `[server]` is the server receiving it
- `[MCP -> agent]` is what comes back to the agent

You can also pass the messages directly to run a fixed conversation:

```
python agent.py "How much is a silent move-out for a 2 bedroom in Beirut next Monday?" "ok book it, I'm Rana, 03 123 456"
```

Some things to try:

- "How much is a fresh start for a studio in Metn this Thursday?", then "book that, Karim, karim at gmail".
  The email gets rejected and the agent asks for it again.
- "I need to move out of my studio this Sunday". We're closed on Sundays.
- "Move-out for a 1 bedroom, one swap and 6 months of storage next Saturday in Beirut, I'm Rana 03123456".
  This one goes through `plan_clean_break`.

## Tests

```
pytest
```

There are 18 tests. They call each tool directly, check every error in the table above and run a few calls
through an in-memory MCP client. They write to a temporary file, so they don't touch `data/bookings.jsonl`.

## Files

- `server.py`: the FastMCP server with the three tools and the resource
- `agent.py`: the agent, connects to the server with `MCPServerStdio`
- `test_tools.py`: the tests
- `data/bookings.jsonl`: created when the first booking request is saved

## Limits

- The date check works on days, not times, and doesn't know public holidays.
- Prices only come from the price list, so no discounts.
- The Swap is priced as one trip and the Memory Vault as one box.
