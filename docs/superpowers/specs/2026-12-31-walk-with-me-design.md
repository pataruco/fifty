# Walk with me: design

Status: draft, waiting for Pedro's approval
Author: Pedro (with Claude as editor)
Date: 31 December 2026

## Why

When someone asks Pedro "how would that work?", he sends one link. The page helps them pick a day, see how to get there and home, and write to him. It follows "Walk with me" in `docs/design/design-brief.md`.

## Goals

- One page, `/join/` and `/es/join/`, that shows every day of the walk from Day 0 to Day 20, grouped by part.
- A guest can write to Pedro about a part or about one walking day.
- Home links to it.
- Each day is one record in the code, so the day pages (`/day/12/`) can use the same records later.

## Not in this slice

- The day pages, `/way/`, the journal, About, and "Add to calendar" files.
- Different versions for On the Way and The Book. Like Home today, the page is the same in every season until those are built.
- Timetables, fares, flight times, hotels, meeting places and meeting times.

## What would make it a failure

- Someone books travel on a distance, train or date that we guessed.
- The join address reaches a public page, the Book or the repository.
- The public repository says where Pedro sleeps. The itinerary and kit list stay out of it.

## Decided by Pedro

- **Day 11 is Ferrol to Pontedeume in one day, about 28 km.** All dates on Home stay as they are.
- **Everything is on one page.**

## Approaches considered

| Approach | Trade-off |
| --- | --- |
| **1. Everything on one page (chosen)** | One link answers the whole question and works without JavaScript. It is long, so it needs links to the parts |
| 2. A short table, plus a page for each day | Quick to scan, but adds 22 pages in each language and hides the travel advice one page deeper |
| 3. Only the best days to join | Shortest, but leaves out most of the days, which the brief asks for |

## The page

In this order:

1. Heading "Walk with me" and a short introduction.
2. Links to the four parts.
3. The notice Home already has about dates in Spain.
4. For the public only: "To join, you need my invite link. If you know me, ask me for it at hola@pataruco.dev."
5. The four parts. Each has Home's name, distance, dates and invitation, then the part's button (guests), then its days. "This opens an email to Pedro…" appears once, under the first button.
6. "I fly home on Sunday 28 May."
7. What a day is like, what to bring, and if I'm early or late.

The brief asks for a table of days. Each day is a block instead, because five columns do not fit at 320 px:

```text
Friday 19 May · Day 12
Pontedeume to Betanzos
Stay overnight
Distance        About 20 km (12 miles)
Effort          Moderate
Getting there   ...
Getting home    ...
[ Message Pedro to join this day ]      guests, walking days only
```

Days without walking show the date, a title and one or two sentences. They have no day button; the part's button covers them.

## The days

Distances in Part 3 are the official guide's, rounded. "TBC" shows as "Distance to be confirmed", and that day shows no effort.

| Day | Date | Stage | km | Effort | How to join |
| --- | --- | --- | --- | --- | --- |
| 0 | Sun 7 May | Arrive in Reading | – | – | – |
| 1 | Mon 8 May | Reading to Silchester | TBC | – | Day trip |
| 2 | Tue 9 May | Silchester to Dummer | TBC | – | Day trip with a change of train |
| 3 | Wed 10 May | Dummer to Alresford | TBC | – | Stay overnight |
| 4 | Thu 11 May | Alresford to Winchester | TBC | – | Day trip |
| 5 | Fri 12 May | Winchester and the South Downs, a loop | 13 | Easy | Day trip |
| 6 | Sat 13 May | Winchester to Eastleigh | 13 | Easy | Day trip |
| 7 | Sun 14 May | Eastleigh to Southampton | 13 | Easy | Day trip |
| 8 | Mon 15 May | Southampton to Portsmouth, then the ferry | – | – | – |
| 9 | Tue 16 May | At sea | – | – | – |
| 10 | Wed 17 May | Santander to Ferrol by bus | – | – | – |
| 11 | Thu 18 May | Ferrol to Pontedeume | 28 | Hard | Fly in |
| 12 | Fri 19 May | Pontedeume to Betanzos | 20 | Moderate | Stay overnight |
| 13 | Sat 20 May | Betanzos to Hospital de Bruma | 24 | Hard | Stay overnight |
| 14 | Sun 21 May | Hospital de Bruma to Sigüeiro | 24 | Moderate | Stay overnight |
| 15 | Mon 22 May | Sigüeiro to Santiago de Compostela | 17 | Moderate | Fly in |
| 16 | Tue 23 May | Rest day in Santiago de Compostela | – | – | Fly in |
| 17 | Wed 24 May | Santiago de Compostela to Negreira | 21 | Moderate | Stay overnight |
| 18 | Thu 25 May | Negreira to Olveiroa | 33 | Hard | Stay overnight |
| 19 | Fri 26 May | Olveiroa to Cee | 20 | Moderate | Stay overnight |
| 20 | Sat 27 May | Cee to Finisterre | 13 | Easy | Fly in |

**Effort** goes by distance: Easy up to 15 km, Moderate from 16 to 24 km, Hard from 25 km. Day 13 is Hard because it climbs into the hills.

**Travel advice** names the place and the kind of transport, never a time. For example, Day 4: "Train from London Waterloo to Winchester, then a taxi to Alresford", and home "Train from Winchester to London Waterloo". Where no public transport is confirmed, the page says "Ask me before you book".

## Facts to check before they are published

The plan starts with these. A fact that cannot be confirmed is left out or shown as "to be confirmed".

- Days 1 to 4: distances measured from the official route file. The itinerary's figures add up to 69 km; the route is about 85 km.
- Days 6 and 7: that Eastleigh is a sensible halfway point, and both distances.
- Day 20: whether 13 km ends in the town or at the lighthouse. Home gives the same figure.
- Every station, bus and airport named in the travel advice.

## The practical sections

Proposed by Claude, for Pedro to correct:

- **What a day is like:** we walk at the pace of the slowest person, stop for lunch, and finish in the afternoon. You can walk part of a day.
- **What to bring:** shoes you have already walked in, a waterproof jacket, a warm layer, water, lunch and snacks, sun cream, blister plasters, your phone and a way to pay. In Spain, your passport or ID card.
- **If I'm early or late:** we agree where to meet by email. On the day I send you a text message if I'm early or late. Check the site before you leave home, because a change of plan appears at the top of Home.

The last sentence is left out until the change-of-plan notice is built.

## How it is built

- **Records:** `packages/shared/src/content/itinerary.ts` gains `DAYS`, with number, date, part, kind (walk, rest, travel), distance or null, effort and how to join. Words stay in `i18n`, keyed by day number, so a missing Spanish day fails the typecheck.
- **One source:** `EASIEST_DAY` and the count of easy day trips come from `DAYS`. The part distances (110, 115 and 90 km) stay typed until the whole route is measured.
- **Page:** a new `join` page in the shared renderer. The join button and part invitation move out of `pages/home.ts` so both pages use them.
- **Addresses:** `/join/` and `/es/join/`; the versions without the final slash redirect. The language link goes to the same page in the other language.
- **The Book** writes the page as `join/index.html`, with no guest content.
- **Home** gains one link, "See every day and how to get there", under the route's introduction. Its Part 2 text changes from "a bus or train" to "a bus".
- **Same rules as Home:** no JavaScript, no new requests, the same security and cache headers, and no phone number or chat link.
- **Spanish** is a first draft for Pedro to rewrite.

## How we know it works

- Days 0 to 20 have no gaps, sit inside their parts, and give 16 walking days. Part 1 has 5 easy day trips. The days in Part 3 and in Part 4 add up to within 5 km of that part's distance.
- A public page and the Book hold no join address and no join button. A guest page has 4 part buttons and 16 day buttons, each with the right date.
- The existing browser checks (accessibility, 320 px, control size, focus) also run on this page, in both languages, for public and guest.
- The smoke test opens `/join/` as the public and as a guest.

## Left to the builder

Class names, exact markup, spacing within the existing styles, and how the day records are typed.
