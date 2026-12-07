# PinnFeed for Hermes Agent

Pinnacle prematch and live odds in Hermes, through [PinnFeed's hosted MCP server](https://pinnfeed.io/docs/mcp?utm_source=hermes-agent.nousresearch.com&utm_medium=referral&utm_campaign=directory-202612): decimal and American prices, the no-vig fair price and probability, margin and max stake on every outcome, the biggest recent price drops and closing odds per event. The package is one MCP connection and one skill. It has no Python code, no local server and no dependencies.

PinnFeed is an independent service, not affiliated with Pinnacle. Odds are information for adults (18+), not betting advice.

## Install

```bash
hermes plugins install pinnfeed
```

Set your key in the active profile's `.env`:

```bash
PINNFEED_API_KEY=...
```

Get a key at [pinnfeed.io](https://pinnfeed.io/?utm_source=hermes-agent.nousresearch.com&utm_medium=referral&utm_campaign=directory-202612). The Free plan (no card) is REST with a 30-second delay on 2 sports and main markets. Paid plans are real time; the Pre + Live WebSocket plan and above add closing odds. Plans: [pricing](https://pinnfeed.io/pricing?utm_source=hermes-agent.nousresearch.com&utm_medium=referral&utm_campaign=directory-202612).

Without the key Hermes does not start the `pinnfeed` MCP server, so the plugin adds no tools. Start a new session after you set the key.

## Tools

| Hermes tool | Use |
| --- | --- |
| `mcp__pinnfeed__get_account` | Plan, sports, rate limit, daily quota, data delay and requests used today. |
| `mcp__pinnfeed__list_sports` | Sports with live and prematch event counts, and whether each is in the plan. |
| `mcp__pinnfeed__search_events` | Find events by sport, team or league text, live or prematch. |
| `mcp__pinnfeed__get_live_odds` | In-play odds for a sport: prices, no-vig fair odds, margin, max stake. |
| `mcp__pinnfeed__get_prematch_odds` | Prematch odds for a sport, soonest first. |
| `mcp__pinnfeed__get_event` | One event with every market. |
| `mcp__pinnfeed__get_drops` | Biggest price drops in the last 1-60 minutes. |
| `mcp__pinnfeed__get_closing_odds` | Closing odds for an event (Pre + Live WebSocket plan and above). |

Markets: moneyline/1X2, handicaps and totals, with alternative lines and periods where offered.

The `pinnfeed` skill tells the agent to read the plan first, find the event id, then fetch prices, drops or closing odds.

## What a user should know

- Requests go to `https://pinnfeed.io/mcp`: the tool names and arguments the agent picks (sport, team or league text, event ids, market, minutes).
- Each request sends `Authorization: Bearer $PINNFEED_API_KEY` and `User-Agent: pinnfeed-hermes-plugin/1.0.0`. The key comes from the profile through Hermes; the plugin reads no files.
- Each tool call counts as one REST request against the key's plan limits.
- No shell commands, local files, background processes, telemetry or self-updater.

## Turn it off

```bash
hermes plugins disable pinnfeed
```

or remove `PINNFEED_API_KEY` from the profile.

## Links

- MCP docs: https://pinnfeed.io/docs/mcp
- REST reference: https://pinnfeed.io/docs/rest

## License

MIT, like the rest of this repository. The PinnFeed service is subject to its own terms at https://pinnfeed.io. Contact: support@pinnfeed.io.
