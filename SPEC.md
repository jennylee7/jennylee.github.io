# SPEC: Croatia Itinerary Planner

A single-page website that suggests personalized travel itineraries for tourists in Croatia and draws them on a map. Not built yet. This file is the plan.

## 1. Purpose and audience

- **Audience:** tourists planning a trip to Croatia.
- **Main job:** the visitor sets their preferences and gets a suggested route. The route appears on a map of Croatia and as a day-by-day list.
- **Despite the repo name, this is not a personal-profile site.** It has no author identity (see section 6).

## 2. Content

### 2.1 Planner form (inputs)
| Input | Control | Options |
|---|---|---|
| Trip length | Slider or number stepper | 2 to 14 days, default 7 |
| Interests (multi-select chips) | Checkbox chips | Beaches, History & culture, Nature & parks, Food & wine, Nightlife, Islands |
| Starting region | Select | Zagreb (Continental), Istria & Kvarner, Zadar & Šibenik (North Dalmatia), Split (Central Dalmatia), Dubrovnik (South Dalmatia) |
| Budget | Segmented control | Budget, Mid-range, Comfortable |
| Pace | Segmented control | Relaxed (fewer stops, more nights each), Balanced, Packed |

Submitting the form (button "Plan my trip") generates the itinerary. Changing any input after the first result regenerates it. A "Reset" link restores the defaults.

### 2.2 Destination data (hard-coded in `data.js`)
About 15 destinations, each with:
`id`, `name`, `region`, `x`/`y` (position on the SVG map), `tags` (matching the interest list), `blurb` (1 to 2 sentences), `highlights` (2 to 3 things to do), `costLevel` (1 to 3), `bestFor`, and `idealNights` (1 to 3).

Planned destinations (north to south, roughly):
Zagreb, Plitvice Lakes, Opatija, Rovinj, Pula, Zadar, Krka and Šibenik, Trogir, Split, Hvar, Korčula, Mljet, Dubrovnik, plus Osijek (optional, Slavonia) and Motovun (Istrian hill town).

All text is written by me and kept factual and neutral. Coordinates and travel times between stops are approximate. The site says so in the footer and does not claim to be exact.

### 2.3 Practical tips section
Short static cards: best seasons (shoulder season May to June, September), getting around (buses, ferries, car rental), money (euro), ferry booking in summer, safety and etiquette basics, and a note to check official sources for current rules. No links to booking sites.

## 3. Page structure (sections of `index.html`)

1. **Header:** site title ("Croatia Itinerary Planner"), anchor nav: Plan, Map, Itinerary, Destinations, Tips.
2. **Hero + planner form:** short headline, one-line pitch, the form above.
3. **Map and itinerary (side by side on desktop, stacked on mobile):**
   - Left: the SVG map of Croatia with all destination pins (dimmed) and the chosen route highlighted.
   - Right: day-by-day list (Day 1: Zagreb, and so on) with the stop name, nights, 2 to 3 suggested activities and an approximate travel leg ("about 2.5 h by road").
   - Empty state before the first plan: "Choose your preferences to see a route."
4. **Destination cards:** grid of all destinations with tag labels. Clicking a card highlights its pin on the map.
5. **Practical tips:** the cards from 2.3.
6. **Footer:** disclaimer about approximate data. Nothing else.

## 4. Design

**Style: Adriatic coastal**, light and airy.

- **Palette (CSS custom properties in `:root`):**
  - Sea blue `#1F6F8B` (primary), deep navy `#12324A` (text and headings)
  - Light sea `#E6F2F5` (section backgrounds), sand `#F6EFE4` (page background)
  - Terracotta `#C8553D` (accent, route line, buttons), olive `#6B7B3A` (nature tags)
  - Text/background contrast must meet WCAG AA.
- **Type:** system font stack only, so there are no external font requests. Serif for headings (`Georgia`) and sans-serif for body. Generous line height, 16px minimum body size.
- **Shapes:** rounded cards, soft shadows, thin wave divider between hero and content (inline SVG).
- **Map look:** Croatia outline in sand/stone fill with sea-blue surroundings, islands as small simplified shapes. Pins are circles with labels. The active route is a terracotta line, drawn with a stroke-dash animation. Stops are numbered in visit order.
- **Imagery:** no photos. Only inline SVG and CSS shapes, so the page stays light.
- **Responsive:** mobile-first. Breakpoint around 900px switches the map/itinerary layout from stacked to two columns.
- **Accessibility:** semantic landmarks, labelled form controls, visible focus states, keyboard-operable chips and cards, map pins focusable with `aria-label`, route description also available as text (the day-by-day list), `prefers-reduced-motion` disables the line animation.

## 5. Technical approach

Plain HTML, CSS and JavaScript. No framework, no build step, no package manager, no server. The site works by opening `index.html` directly in a browser (so no ES modules or `fetch` of local files, which fail on `file://`).

### 5.1 Files (all in this folder)
```
index.html     start page, all markup and the inline <svg> map
style.css      all styles
data.js        destination data and route-leg table (plain global, loaded first)
script.js      planner logic and rendering (loaded after data.js, with defer)
SPEC.md        this file
```
All links and assets use relative paths (project rule).

### 5.2 Itinerary algorithm (client-side, deterministic)
1. **Stops count** from days and pace: Relaxed about days/2.5, Balanced about days/2, Packed about days/1.5 (rounded, minimum 2, maximum 8).
2. **Score each destination:** +2 per matching interest tag, plus a bonus for lower `costLevel` when budget is Budget, or for higher when Comfortable. A small penalty for distance from the start.
3. **Pick the top N,** always including the starting region's main city as stop 1.
4. **Order the stops** with a nearest-neighbour pass from the start, using straight-line distance on map coordinates (good enough for a coastal north-to-south country). No return to start is forced.
5. **Distribute nights** across stops proportional to `idealNights`, adjusted so the total equals the trip length.
6. **Per stop, choose activities** from `highlights`, preferring those matching the chosen interests.
7. **Travel legs:** approximate hours from a small lookup, falling back to distance divided by an average speed. Labelled "about".

### 5.3 Rendering
- Pins and route are drawn by JavaScript into the existing SVG (`<g id="pins">`, `<path id="route">`). The route is a polyline through the ordered stops.
- Itinerary list built with DOM methods (`createElement` and `textContent`), not `innerHTML` with data, to avoid injection habits even though all data is local.
- State lives in one plain object. Form changes call a single `render()`.
- The most recent form choices are kept in `localStorage` only, as a convenience. This is the single exception to "no stored data" and holds no personal information. If `localStorage` is unavailable the site still works.

### 5.4 Map asset
Hand-simplified SVG outline of Croatia (the crescent shape with the Dalmatian coast and a few major islands), drawn in a fixed `viewBox`. Destination `x`/`y` values are positioned in that viewBox and visually checked against real geography. It is stylized, not cartographically accurate, and is labelled as such.

### 5.5 Quality checks (when built)
- Manual test in current Chrome, Firefox and Edge, on a narrow mobile viewport and on desktop.
- Test the extremes: 2 days and 14 days, every starting region, no interests selected (fall back to a balanced mix), all interests selected.
- Check that total nights always equal the chosen trip length and that no stop appears twice.
- Keyboard-only pass and a contrast check.
- No console errors, no network requests at all (verify in dev tools).

## 6. What must NOT be on the site

- **No personal information:** no name, photo, bio, email, phone, social links, or location of the author. The footer and `<title>` carry none.
- **No tracking:** no analytics, no cookies, no cookie banner, no third-party scripts, fonts, maps, or CDNs. The only browser storage is the form-preferences note in 5.3.
- **No commercial content:** no ads, booking links, or affiliate links.
- **No heavy or distracting media:** no stock photos, video, autoplay, or sound.
- No account, login, or server-side code.

## 7. Out of scope (for now)

Other languages (English only), real turn-by-turn routing, live prices or availability, saving or sharing itineraries by link, printing or PDF export, a backend. Any of these could be a later phase.

## 8. Open questions for build time

- Final destination list and blurbs (a first draft will be written, to be reviewed).
- Whether to add a "Print itinerary" stylesheet later.
