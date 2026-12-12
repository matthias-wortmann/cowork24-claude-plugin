<img src="plugins/cowork24/.claude-plugin/icon.png" alt="cowork24" width="96" height="96">

# cowork24 for Claude

Find, compare and book workspaces on [cowork24.ch](https://www.cowork24.ch) from Claude:
coworking desks, private offices and meeting rooms in Swiss cities, plus airport lounges in
Switzerland and abroad. Prices and open times are live. Payment always happens on cowork24.ch,
never in the chat.

## Install

In Claude Code:

```bash
claude plugin marketplace add matthias-wortmann/cowork24-claude-plugin
```

```bash
claude plugin install cowork24@cowork24
```

In claude.ai and Claude Cowork, add cowork24 from the plugin directory once it is listed there.

## What it does

| Skill | Use it for |
| --- | --- |
| `find-workspace` | "Find me a coworking day pass in Zürich under CHF 40" |
| `book-space` | "Is this meeting room free next Wednesday 9 to 12, and what does it cost?" |
| `plan-team-day` | "Workshop for 8 people in Zürich next Thursday, compare three rooms" |
| `manage-bookings` | "What have I booked on cowork24?" and cancelling an open request |

## Connectors

| Connector | Endpoint | Sign-in | Tools |
| --- | --- | --- | --- |
| `cowork24` | `https://mcp.cowork24.ch/mcp/claude` | none | `search_spaces`, `get_space_details`, `check_availability`, `get_price_quote`, `prepare_booking` |
| `cowork24-account` | `https://mcp.cowork24.ch/mcp` | cowork24 account (OAuth) | the five above plus `list_my_bookings`, `cancel_booking` |

Searching, pricing and preparing a booking need no account. `cowork24-account` is optional
and only needed to see or cancel your own bookings.

## Data and payment

- The `cowork24` connector is anonymous. It receives search parameters (place, dates, seats,
  budget, listing) and returns public listing content.
- `prepare_booking` creates no reservation and takes no payment. After you confirm, it
  returns a link to the checkout on cowork24.ch, where you sign in and pay.
- `cowork24-account` acts as you on cowork24.ch after you sign in. It can list your bookings
  and cancel a request that the host has not accepted yet, each time only after you confirm.
- Privacy policy: https://www.cowork24.ch/privacy-policy
- Terms: https://www.cowork24.ch/terms-of-service

## Support

support@cowork24.ch · [cowork24.ch/p/about](https://www.cowork24.ch/p/about)

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT. cowork24 is a service of Pinnacle Interactive GmbH.
