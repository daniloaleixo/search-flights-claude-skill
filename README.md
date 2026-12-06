<div align="center">

# ✈️ 🏠 Trip search skills for Claude Code

**Compare flights door to door and Airbnb stays against your own must-haves,
then get one honest board to decide on.**

[![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-D97757?logo=anthropic&logoColor=white)](#-install)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-3776AB?logo=python&logoColor=white)](#requirements)
[![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)](#requirements)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Buy me a coffee](https://img.shields.io/badge/Buy_me_a_coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daniloaleixo)

![The flight board's masthead: cheapest fare 879 EUR from Frankfurt, cheapest
door to door 939 EUR from Berlin](docs/board-masthead.png)

</div>

---

The cheap number Google Flights shows you is usually not the cheap number, and
the cheapest fare is often not the cheapest trip. The Airbnb filter that says
"Air conditioning" is the host's word, not a fact. These skills drive the real
sites in your own Chrome, read what the results pages actually return, check
what can be checked, and say plainly what nobody checked.

| Skill | Ask Claude something like | You get |
|---|---|---|
| ✈️ [**flight-search**](#flight-search) | "Compare flights to Sao Paulo leaving 19–23 Dec, back 9–12 Feb, from Berlin, Frankfurt, Munich or Prague" | A fare board priced from your front door: trains, forced hotel nights and night layovers included |
| 🏠 [**airbnb-search**](#airbnb-search) | "Find a place in Copacabana for 5, AC and parking, max 4 blocks to the beach, under €1200, 22 or 23 to 27 or 28 Jan" | A ranked, sortable board of every listing that passes your must-haves, across every date combination |

## Contents

- [Install](#-install)
- [✈️ flight-search](#flight-search)
- [🏠 airbnb-search](#airbnb-search)
- [Principles both skills share](#-principles-both-skills-share)
- [Limits](#limits)
- [Development](#-development)
- [Support the project](#-support-the-project)

## 📦 Install

From inside Claude Code:

```
/plugin marketplace add daniloaleixo/search-flights-claude-skill
/plugin install flight-search@daniloaleixo
```

The plugin ships both skills. Or clone the repo and symlink the ones you want:

```bash
git clone https://github.com/daniloaleixo/search-flights-claude-skill.git
cd search-flights-claude-skill
ln -s "$PWD/plugin/skills/flight-search" ~/.claude/skills/flight-search
ln -s "$PWD/plugin/skills/airbnb-search" ~/.claude/skills/airbnb-search
```

Use one method or the other, not both, or each skill loads twice.

### Requirements

- **Claude Code**
- **The Claude in Chrome extension.** The skills read real result pages in your
  real browser. There is no API behind them.
- **Python 3.9 or newer.** Standard library only, nothing to `pip install`.

---

<a id="flight-search"></a>

## ✈️ flight-search

Give it a destination, a set of origin airports, a departure window and a
return window. It drives Google Flights through generated deep links, reads
every results page, and builds one HTML board.

Every screenshot below comes from one real run: Berlin to Sao Paulo, six
origins, five departure dates against four return dates, **462 fares from 43
page loads**.

### The two headline numbers

The cheapest fare in that run was **879 EUR from Frankfurt**. The cheapest trip
was **939 EUR from Berlin**, because Frankfurt is four and a half hours from the
front door and Berlin is one. A fare-only board would have sent this traveller
to the wrong airport.

A checkbox under the headline switches the board between two worlds: one that
counts the hotel a flight forces when you can't reach it on the day, and one
that doesn't, for a traveller with a free bed somewhere. Only the money moves.
The hours stay the same.

### Every airport, every date pair

![One grid per departure airport, outbound date down the side and return date
across the top, all sharing one colour scale](docs/board-matrices.png)

One grid per departure airport, all on a single colour scale, so a cell means
the same fare whichever airport it sits under. Cells nobody measured say
`not determined`. An empty cell would read as cheap; this one reads as
unchecked, which is what it is.

### Every fare captured

![The board table sorted cheapest first, with fare, door-to-door cost, route,
times, stops, duration and carriers](docs/board-table.png)

Every fare, cheapest first, with both money columns sortable. Look at the
Munich row: an 882 EUR fare becomes **1001 door to door** (`+74 train, +45 bed`),
because that departure is too early to reach by train. The fare column itself
never changes. The ground journey sits next to it.

<details>
<summary><b>Everything it handles</b> (searching, costing, judging, refusing)</summary>

#### Searching

- **One sweep across the whole grid.** Every origin against every date pair, in
  one search per date pair rather than one per airport.
- **Stop budgets per origin.** A sweep runs at the lowest budget across your
  origins. Any origin allowed more stops gets its own backfill search afterwards.
- **The Cheapest tab, or nothing.** Google's Best and Cheapest tabs are two
  different result sets. On FRA→GRU the Best tab's cheapest row was 1159 EUR
  and the Cheapest tab's was 879 EUR. Ingest refuses any capture whose page
  didn't report both "Sorted by price" and the Cheapest tab.
- **Waits for the page to settle.** On one measured page the top fare moved
  from 1025 to 982 EUR between the loading state and the settled one.
- **Reads visible page text.** The browser bridge truncates returned values at
  about a thousand characters, so the parser works from the full page text.
- **Tracks coverage.** An origin that never returned a usable page is named on
  the board, not quietly left out.

#### Costing

- **Door to door.** Fare, plus the train at both ends, plus any night the
  journey forces.
- **Reachability.** Work back from departure through check-in and the train. If
  that lands before the first train of the day, the trip carries a hotel. The
  same rule runs in reverse against the last train home. On the Sao Paulo run,
  174 of 462 fares were unreachable on the day.
- **Three kinds of bed.** Before the flight, during a long night layover, and
  after a landing that misses the last train.
- **Journey time, not air time.** A 13-hour flight from Amsterdam is a 28-hour
  journey from Berlin.

#### Judging

- **Night layovers are detected, not assumed.** Any layover overlapping 23:00
  to 06:00 (configurable), on the local clock at the stop.
- **A night layover has to earn its place.** It must save at least 150 EUR or
  20% against the cheapest trip without one, whichever is easier to clear.
- **The shortlist is picked by role, not rank:** cheapest door to door,
  cheapest fare, cheapest with no night layover, the night layover that pays
  for itself, and the shortest door to door. It's recomputed for each world.
- **Every origin gets looked at.** Expansion opens at least one itinerary per
  origin before spending the rest of the budget on the cheapest ones.

#### Refusing

The board raises an error rather than draw something misleading:

- **An unchecked baseline.** If a cheaper trip nobody opened could be the real
  no-night-layover baseline, the run stops. On the Sao Paulo re-run this fired,
  and it was right.
- **A half-priced airport.** A non-home airport missing `hotel_eur`,
  `first_train` or `last_train` is refused outright.
- **Unknown is never drawn as clean.** An unpriced bed is unknown, not free.
- **The board states its own limits** in a caveats section: backfilled origins,
  estimated numbers, itineraries that couldn't be found again.

</details>

### Running a search

```bash
cp ~/.claude/skills/flight-search/params.example.json params.json
```

Edit it, then ask Claude in your own words:

> Compare flights to Sao Paulo leaving between 19 and 23 December and coming
> back between 9 and 12 February, from Berlin, Frankfurt, Hamburg, Munich,
> Prague or Amsterdam, using params.json.

Claude sweeps, ingests, opens the finalists to read their layovers, re-checks
the shortlist against a live search, and publishes the board. It takes a while:
the first real run was 43 page loads. Output lands in `flight-runs/<timestamp>/`
in your working directory.

<details>
<summary><b>The params file</b></summary>

The example is a real Berlin to Sao Paulo run, so its origins and ground prices
belong to one traveller. Replace them with yours.

| Block | What it sets |
|---|---|
| `dest`, `dep_window`, `ret_window` | Where and when, each window a date range |
| `origins` | Airport codes with a `max_stops` budget each; one may be `"ground": "home"` |
| `ground` | Per airport: train fare, hours from front door to terminal, hotel price, first and last train |
| `ground_timing` | `check_in_hours`, `disembark_hours`, `hotel_arrive_by` |
| `layover_hotel` | `min_hours` before a night layover is worth a bed, and prices per airport |
| `night_layover_window` | The band that makes a layover a night layover, 23:00 to 06:00 by default |
| `night_discount` | What a night layover must save to be worth it: `abs_eur`, `pct`, whichever is easier |

An airport with no `ground` entry gets no door-to-door figure, and the board
says so. `references/ground.md` inside the skill explains the model and shows
the Berlin numbers in full.

</details>

---

<a id="airbnb-search"></a>

## 🏠 airbnb-search

Give it a place, a set of dates you can live with, and your list of must-haves
and nice-to-haves. It searches Airbnb from your logged-in Chrome tab for every
date combination, opens every listing that survives the cheap checks, and
publishes one ranked board.

### What makes it different

- **Every date combination is its own search.** "22 or 23 until 27 or 28" runs
  as four searches. Airbnb's "± 1 day" toggle isn't used, because it blends
  results and you can't tell which dates a price belongs to.
- **It notices when Airbnb truncates results.** Airbnb serves at most 270
  listings per search. On the Rio run, one map box returned exactly 270 while
  the page said 354 existed. The skill flags capped searches as `TRUNCATED`,
  splits the area into smaller boxes, and dedupes by listing id.
- **Must-haves are confirmed on the listing page.** The search filter only
  narrows the search. Each survivor's page is opened to check guest capacity,
  the full amenity list (including what's listed as missing), and the
  description. Square metres come from the description or are marked unknown.
- **Distance is measured honestly.** Airbnb blurs map pins by up to about
  150 m. Distance is measured from the pin to the real beachfront road
  (OpenStreetMap geometry), converted to blocks with a measured block length,
  with some slack added rather than a hard cutoff.
- **Budgets work the way people say them.** "No more than €1200, or €250 a
  night" means either cap qualifies, applied to the all-in total.

### The board

Switch between date pairs (or "cheapest of N"), rank by overall, price,
features, reviews, beach distance or size, filter by area or bedrooms, and see
every excluded listing along with the must-have it failed. The board can be in
English or Brazilian Portuguese.

Ranking blends three things, with weights you set:

- **Price:** percentile rank on the selected dates, so one €10k penthouse
  doesn't flatten everything else.
- **Features:** weighted share of nice-to-haves met.
- **Reviews:** rating pulled toward 4.6 by three phantom reviews, so a 5.0
  from 3 reviews ranks below a 4.9 from 200.

### Running a search

Ask Claude in your own words:

> Find an Airbnb in Copacabana or Ipanema for 5 people, checking in the 22nd or
> 23rd of January and leaving the 27th or 28th. Must have wifi, AC and a garage
> spot, max 4 blocks from the beach, under €1200 total. Ideally 3 bedrooms, sea
> view and free cancellation.

Claude turns that into `params.json` (starting from `params.example.json`, the
real Rio run), harvests, opens the survivors, builds the board and publishes
it. Opening listings takes about 4 seconds each (355 took around 25 minutes).
Runs land in `airbnb-runs/<date>-<place>/` in your working directory.

Before recommending a winner, the skill re-opens that listing for your chosen
dates and reads the total from the booking panel.

---

## 🧭 Principles both skills share

1. **Never record a price the search didn't return.** Date pickers, price
   calendars and flexible-date blends are caches or mixtures. On one measured
   query, the Google Flights calendar quoted 977 EUR for a search whose own
   results showed 861 EUR.
2. **Unknown is never drawn as fine.** An unchecked cell, an unpriced bed or an
   amenity the host didn't confirm is labelled as unknown.
3. **Compare, don't fold in.** A fare stays a fare. The ground journey and
   forced nights sit beside it as a second figure.
4. **Re-check before recommending.** A captured price describes the moment it
   was captured. The final pick is checked live again.
5. **Your data stays yours.** Runs are written to your working directory,
   never into the installed skill.

<a id="limits"></a>

## ⚠️ Limits

- **It is scraping.** Both skills read what the page shows, which is the most
  stable surface available, but Google and Airbnb can change their pages. A run
  that returns zero rows from a page that loaded is a parser problem, not an
  empty result, and the skills stop and say so.
- **Open jaws cost you the Cheapest tab.** Google's multi-city results page has
  no tabs, so the example sets `open_jaw: false` and sweeps round trips. The
  board shows what that costs:

  ![A six by six departure-by-return airport matrix with fares on the diagonal
  only](docs/board-return-matrix.png)

  Six of 36 cells exist. The others weren't expensive; they were never priced.
- **Some numbers are estimates, and are labelled.** In the flight example, the
  train fares are real ticket prices. The hotel prices are not.
- **A row is not a permalink.** Prices move between passes, which is why the
  shortlist is always re-checked.

## 🛠 Development

```
.claude-plugin/marketplace.json     this repo as a plugin marketplace
plugin/
  .claude-plugin/plugin.json
  skills/
    flight-search/
      SKILL.md                      the instructions Claude follows
      params.example.json           a real run, to copy and edit
      references/ground.md          the ground journey model
      scripts/                      URL building, parsing, costing, rendering
      tests/
    airbnb-search/
      SKILL.md
      params.example.json           the Rio run
      references/                   beachfront geometry
      scripts/                      planning, harvest, merge, board
      tests/
```

Run each skill's tests from its own directory:

```bash
cd plugin/skills/flight-search && PYTHONPATH=. python3 -m unittest discover -s tests -t .
cd plugin/skills/airbnb-search && PYTHONPATH=. python3 -m unittest discover -s tests -t .
```

The golden tests in `flight-search/tests/test_tfs.py` pin the Google Flights URL
encoding against three links verified on the live site. If they fail, Google
changed the format.

## ☕ Support the project

If these skills saved you money on a trip, consider buying me a coffee. It
keeps the parsers up to date when Google and Airbnb change their pages.

<a href="https://buymeacoffee.com/daniloaleixo"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=☕&slug=daniloaleixo&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff" alt="Buy me a coffee" height="48"></a>

Bug reports and pull requests are welcome too, especially when a page layout
changes and a run comes back empty.

## 📄 License

MIT. See [LICENSE](LICENSE).
