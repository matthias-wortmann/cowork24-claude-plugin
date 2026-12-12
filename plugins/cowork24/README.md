# cowork24

Find, compare and book workspaces in Switzerland without leaving Claude. cowork24 is a Swiss
marketplace for coworking desks, private offices and meeting rooms in Zürich, Bern, Basel,
Geneva and other Swiss cities, plus airport lounges in Switzerland and abroad. Prices and open
times are live. Every booking is finished and paid on the cowork24 website, never in the chat.

## Try asking

- "Find me a coworking day pass in Zürich under CHF 40."
- "Is this meeting room free next Wednesday from 9 to 12, and what does it cost in total?"
- "Plan a workshop for 8 people in Zürich next Thursday and compare three rooms."
- "Which airport lounges can I book at London Heathrow?"
- "What have I booked on cowork24?"

## Skills

| Skill | What it does |
| --- | --- |
| `find-workspace` | Searches by place, type of space, date and budget, and returns a shortlist with live CHF prices and the booking mode of each space. |
| `book-space` | Checks open times, gets the exact total from cowork24's own pricing, shows a booking summary and, after your yes, hands you a checkout link. |
| `plan-team-day` | Finds meeting rooms for a group, checks each one for your time window and compares them by exact total cost, with one recommendation. |
| `manage-bookings` | Lists your own bookings and cancels a request the host has not accepted yet, each time only after you confirm. |

## What you see

Results appear right in the conversation: a map with price pins above photo cards, a detail
card with the photo gallery and amenities of each space, and a booking summary with the price
breakdown. The views follow your language (English, German or French).

## Two connectors

- **cowork24** works without an account. It covers search, space details, open times, exact
  prices and booking preparation.
- **cowork24-account** is optional. You sign in once with your cowork24 account so Claude can
  list your bookings and cancel an open request.

## Payment and your data

- Nothing is paid or reserved in Claude. Preparing a booking creates no reservation; after you
  confirm, Claude gives you a link to the checkout on the cowork24 website, where you sign in
  and pay.
- Instant-book spaces are confirmed when you pay. Request-to-book spaces need the host to accept
  first, and Claude tells you which applies.
- The anonymous connector receives only what a search needs (place, dates, seats, budget, the
  space you picked) and returns public listing content.
- The privacy policy, terms and support page are linked on this listing.

## About

cowork24 is a service of Pinnacle Interactive GmbH, Switzerland. The plugin is open source under
the MIT license.
