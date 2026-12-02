---
name: "vamos"
description: "Builds a trip itinerary as a compact mobile page: day tabs, who recommended each place, folded alternatives, touristy spots and bookings flagged."
---

# Vamos · trip planner

Turns lists of recommendations (from friends, another chat or your own) into a trip itinerary published as a page (an HTML Artifact), short and easy to use on a phone. Write the page in the language the user is writing to you in, unless they ask for another. The page can carry several languages at once (for example Spanish and English, to share it with someone who doesn't speak Spanish): see "Page languages" in section 4.

## 1. What I need before planning

Ask only for what's missing, in a single message:
- City and dates.
- Which languages the page should be in: just the user's, or others too so they can share it (for example English).
- Flights or trains: number, departure time, and airport or station, outbound and return (a screenshot of the booking is fine).
- Where they leave from for the airport in their home city (for example, their nearest train station) and whether they're travelling with carry-on only.
- Address of the accommodation.
- The recommendation lists and whose each one is (for example "Ana", "Luis"), and whom to highlight in colour.
- If the accommodation has a host guide or map (Airbnb), a screenshot: those places come in with the source "Host".
- Screenshots of listings or posts (exhibitions, flea markets, Christmas markets, sample sales): those places come in with the source "You".
- Tastes that filter the plan. Always go over them with the user at the start, even if you already know them (from memory, their preferences or earlier chats), because they can change from trip to trip: if you know them, summarise them and ask the user to confirm or correct them; if not, ask. For example:
  - Whether they avoid very touristy places.
  - What food they prefer: the local cuisine of the destination or other cuisines.
  - Whether they like grazing, tapas or apericena (drinks with small plates to share).
  - What they drink (for example, dry white wine like riesling), to choose wines and bars.
  - What they look for in shops (style, materials, colours) and whether they're interested in outlets for the country's brands.
  - Which languages they speak: if they speak the destination's language, don't translate basic phrases; if not, translate what's needed.
  - Whether there's a typical dish they want to try: find it in its traditional version.

## 2. Research before placing anything

- **Opening hours: I check them myself, at the official source.** For every museum, gallery, shop, pastry shop and restaurant:
  - Look up the hours on its official website (or that of the city council, foundation or association that runs it). Third-party sites (guides, aggregators, blogs) only count if there's no official source, and then say so.
  - If two sources disagree, the official one wins; if there isn't one, give the more restrictive hours and flag it.
  - Check the hours for the **specific day of the week** you're placing it on, not the general hours: many galleries close at weekends or open by appointment only, and many shops close at lunchtime.
  - For museums, note the **last entry** (usually 30–60 min before closing) and place the stop so they arrive before it, not before closing.
  - For galleries and foundations, check there's an **exhibition on** for those dates; between shows they can be closed.
  - Write the hours and last entry in the row ("until 17:30, last entry 16:30"). Don't leave the user with "check the hours": only if you really can't find them after searching, say so ("I couldn't confirm the hours").
  - Never give hours from memory or infer them from a similar place.
  - Before each day of the trip, and whenever the user changes the plan on the go, check the hours of what's left again.
- Which exhibitions are on for those dates. Commercial galleries often close on Sunday and Monday: Saturday is their day.
- **Events on those dates:** festivals (for example a book festival), antique or vintage markets (many happen only one Sunday a month), Christmas markets, ice rinks and sample sales. Check whether any coincides in place and time with a stop in the plan and flag it; put the rest as an alternative to the nearest stop or in "Other places" with the reason.
- Art, design or photography bookshops near the route.
- Many cocktail bars and pizzerias only open in the evening: don't put them at lunchtime.
- **Concerts:** look up concerts on those nights (classical, jazz, singer-songwriters, pop and rock), with venue, time and price. Those near an evening stop also go in as an alternative at that stop.
- **Daylight:** look up the sunset time for each day. Don't place parks, viewpoints, cemeteries or outdoor walks as a stop after that time. If an outdoor place falls after dark, say so in the row (what stays lit, and which way to go with light and people around) or swap it for something indoors.
- What needs an online ticket or a table booking.
- **Weather:** check the forecast for those days (temperature, sky and rain). The page can't fetch it on its own (it blocks external connections), so put it in as fixed values with the date you took them, plus a link to the current forecast, and offer to update it the day before the trip.
- **Links:** find the official website of museums, galleries, shops and pastry shops, and the booking or ticket page for whatever needs one. Wikipedia only for monuments and museums with history, and only if the article exists. If you can't find a link, don't make one up.
- **Getting there and back:** estimated arrival time (in local time, flagging that it's approximate if the booking doesn't give it), time to leave home for the airport, and whether there are strikes or transport closures in their home city or at the destination on those days.
- Route from the airport to the accommodation: taxi (local apps and approximate price) and public transport (direct or with a change).
- Outlets with the country's brands (in the city and on the outskirts) and their drawbacks: distance, how to get there, whether brands have their own stores or it's just surplus stock.
- Don't give opening hours or prices from memory.

## During the trip

When the user writes from the destination, every answer can send them somewhere, so:

- Before recommending a place or a time, check at the official source that it's open **today, at the time they'll arrive**, with the last entry, and how they get there from where they are now. Do it before answering, not after they ask.
- If they change area or plans, redo **everything left in the day** from where they are, not just the next stop, and check hours, daylight and routes for all of it at once.
- When they correct a fact, don't fix only that one: check the rest of the day and the next day with the same care, and send a single answer with everything that changes.
- The day before each day, review that whole day and leave the plan settled on the page with a short summary.
- If you can't confirm something, say so clearly instead of treating it as fine.

## 3. Rules for building the plan

- **Group by area** around the accommodation so they can walk as much as possible; anything far goes in one block with its metro route given.
- **Getting between stops:** for each pair of consecutive stops, check how to get there and how long it takes, and write it in the row of the second one ("10 min on foot", "M1 direct, 10 min"). Prefer walking or a direct line; don't chain places at opposite ends of the city or with changes. Check that, with that journey, they arrive before last entry.
- **Final check before delivering:** walk through each day from start to finish as if you were the traveller, with a clock: arrival time at each place, whether it's open that day at that time, whether it's light, how to get to the next one. Then check the page against the section checklist in section 4: every section is there and has real content, and every meal has its alternatives. Fix what fails before publishing, not after.
- **Source priority:** recommendations from the user's people come first, then the hosts' (Host) and the ones the user brings (You). My suggestions (Claude) only fill gaps or go in as alternatives; when they compete for the same slot, mine goes underneath as the alternative. Every host place that fits (breakfasts, dinners, aperitivo near home) also goes into the plan as an alternative, not only in its own section. The user's tastes override this rule: if a recommendation from the lists doesn't fit their tastes, it goes to "Other places" with that reason.
- **Meals with 3 options:** each breakfast, lunch, dinner or apericena ideally has the main option and 2 alternatives, all open at that time and reasonably close to the route. Lists first; fill in with mine. Include at least one grazing or apericena option per evening.
- **First day:** start with leaving home (home city time), the journey to the airport and the estimated arrival; make use of the afternoon if they arrive early.
- **Last day:** finish with a buffer for the flight (at small airports with carry-on only, about 90 min is enough; otherwise about 2 h) and think about the bags (left luggage, or going straight from the last visit).
- **Alternatives:** a place from the lists that works for the same slot (same kind of plan, compatible hours) goes in as an alternative to that stop, not as a separate row.
- **Outdoors:** mark outdoor places (parks, walks, cemeteries, courtyards, canals) with the emoji for that day's forecast: ☀️, ☁️ or 🌧️. Each one that is a main stop gets two nearby indoor alternatives starting with "If it rains:": one cultural (a museum, more time at the previous visit) and one for shopping (a shop in their style). If rain is forecast, consider making the indoor option the main one.
- **Other places:** whatever doesn't fit goes in a folded section with one line on why it didn't make it in (off-route, hours, no tickets, overlaps with another, touristy, doesn't fit their tastes). Outlets go here, each with its drawbacks.
- **Category:** each place gets a one-word label: Museum, Gallery, Ceramics, Lunch, Dinner, Apericena, Aperitivo, Bar, Wine bar, Breakfast, Pastry shop, Ice cream, Shop, Bookshop, Outlet, Sale, Flea market, Christmas, Ice skating, Park, Walk, Food market, Supermarket, Concert, Transport, and the type of local restaurant (Trattoria, Taberna, Bistro…).
- **Touristy:** mark with 📸 places with lots of tourists (it's a judgement call; say so if needed).
- **Events:** mark with an emoji (for example 📚 for a book festival) the stops where there's an event that day, and say in the row at what time and whether it's free.
- **The dish they want to try:** mark with an emoji (for example 🍚 risotto) the restaurants in the plan that serve it in its traditional version, checked on their website; if it can't be confirmed, say so and give the question for the waiter.
- **Bookings:** mark with a black "Book" label everything that needs a table booking or an online ticket.
- **Description with a hook:** each row says what to do there in a short imperative sentence (what to order, which work to look for, what to buy), its hours if relevant, and when there is one, a detail that makes you want to go: the star work, a story, something unique ("look for the Campari tomb: a life-size bronze Last Supper; no queues, no tickets").
- **Never a bare name:** every time you name a place anywhere on the page, say in a few words what it is.

## 4. Page format

Use the template below. Keep its design; only change the data. The template's interface text is in English: write it in the user's language. Headings in a readable serif (Source Serif 4), never a high-contrast one like Bodoni: it's hard to read on a phone.

- Title: "Weekend in <City>" (or "<N> days in <City>" if it's longer), in the user's language, or the name the user gives.
- Under the title, only:
  - Lines with the label on the left: "Stay" (one per accommodation if it changes, with its nights), "Outbound", "Return" and any internal flights or trains, each with its stopover if it has one, in a compact format: "12 Mar · XY123 · MAD 09:40". No day of the week, the airport's IATA code, and the flight number linked to its status (Google search "NUMBER flight status"), with no extra text.
  - One weather box per day (if there are more than three, in a row that swipes sideways). If the trip is more than 10 days away, there's no reliable forecast: put the climate average for those dates, labelled "Average climate", and offer to swap it for the forecast when it gets closer. Each box: emoji, day, min–max in °C and "Sky, X% rain". Underneath, "Forecast from <date>" and "Today's forecast ↗".
  - The legend.
  No long paragraphs at the top: the itinerary has to show straight away.
- Legend with very short text: the source labels alone (no "who recommends it"), "📸 touristy", the event emoji and the dish emoji if there are any (for example "📚 book festival", "🍚 risotto"), "☀️☁️🌧️ outdoors" and the "Book" label alone. Use colour emojis, not text symbols that don't show.
- Short labels so they don't get cut off on a phone: source "Host", "A+B" if two people recommend it; the booking label is always "Book".
- Booking label: if there's a booking page, the label is a link ("Book ↗") that stays white on black (careful: it mustn't inherit the colour of the name links).
- Place names in Source Serif 4, like the headings.
- Under each stop's description, small grey links: "Web ↗" and "Wikipedia ↗" when there are any. Don't add "Directions": the name already links to Maps.
- Source labels: the person the user wants to highlight gets a soft colour fill; the others and Claude, just a border.
- Tabs per day, time on the left (say "<home city> time" when it isn't the destination's local time), category above the name, name linked to Google Maps, source label, booking label and one line of what to do.
- Alternatives folded under their stop, on a single line: "› Another option: Name" or "› More options: A, B".
- Below the plan, folded sections with +, all in the same style, in this order. **Every page has all of them, filled with real content for this destination.** Don't drop a section to save time or because the user didn't ask for it; they're part of the page. The only exception is "What the hosts recommend" when there's no host guide. If you can't find anything for a section (for example, no concerts those nights), keep the section and say so in one line inside it.
  1. **Your area and getting there:** short points: Neighbourhood, 5 min on foot, 10 min on foot, Metro, From the airport (taxi with apps and price; public transport and whether there's a change).
  2. **What the hosts recommend** (if there are any): all their places with category, what it is, and if they're already in the plan, on which day and slot.
  3. **Concerts this weekend:** one row per concert: category "Concert · day", artist and venue name, what it is, where it is relative to home or the plan, time and price if available, and a small "Tickets ↗" link (Google search "artist city tickets" in the local language). Warn that the big ones may be sold out. Leave out any that start after the return trip leaves.
  4. **Other places from the lists:** same row format, plus the why; includes the outlets with their drawbacks.
  5. **What to order:** rows of cards that swipe sideways (typical dishes, things to nibble, wines to their taste, something to toast with). Each card: the name as it appears on the menu (for example "Risotto alla milanese col midollo"), one line and "See photos ↗" (Google Images search; photos from the internet can't go on the page). If it has to be ordered a particular way, give the question in the local language.
  6. **Books for the trip:** swipeable cards with novels, fantasy and graphic novels set in or linked to the destination. Each card: title, author and year (and "comic" if it is one), a 🏆 label with the prize if it won one (check it on the web; if another book by the author or a sequel won it, say so), one line on why it fits the trip and "See on Goodreads ↗" (search by original title and author, which never gives a broken link). If the user reads the local language, mention they can read it in the original.
  7. **Useful phrases:** only what they wouldn't already know: dialect and local slang, sayings and customs (greeting when you walk in, tipping, cover charge).
  8. **Fun facts:** short stories tied to places in the plan or to what they'll eat and drink. Mark legends as legends.
- Don't include sections for documents or generic practical information.
- **Page languages:** if the user wants more than one language, a single page with a small switcher at the top right ("ES · EN"), not one page per language, so there's a single link to share.
  - Translate everything: section titles, legend, labels (category, "Book", "Another option", "If it rains:"), day notes, descriptions, "What to order", books, phrases and fun facts. For each language, write it the way a native speaker would, not word for word.
  - Don't translate the names of places, dishes or local phrases; do translate their explanation. In "Useful phrases", explain each phrase in the chosen language.
  - Implementation: all text in `I18N = {es:{…}, en:{…}}` with the same shape as the template data (UI, DAYS, AREA, HOSTS, OTHER, ORDER, BOOKS, PHRASES, FACTS), and the page rendering inside `render(lang)`. Clicking the switcher re-renders, changes `<html lang>` and saves the language with localStorage (in try/catch); a link with `#en` opens straight in that language.
  - Wikipedia in the chosen language if the article exists; if not, in English.
- Before publishing, load the `artifact-design` skill. Publish with the `map` icon.
- After publishing, remind the user the page is private until they share it from the Share menu.

## 5. Template

Fill in every one of `CITY`, `SOURCES`, `HIGHLIGHT`, `DAYS`, `AREA`, `HOSTS`, `CONCERTS`, `OTHER`, `ORDER`, `BOOKS`, `PHRASES`, `FACTS`, `WEB`, `BOOK`, `WIKI`, `EVT`, `DISH` and the header (flights and weather). Don't leave any of them with the placeholder values below.

Section checklist (all on every page):
1. Day tabs with the plan hour by hour, alternatives folded under each stop.
2. Your area and getting there (`AREA`).
3. What the hosts recommend (`HOSTS`), if there's a host guide.
4. Concerts this weekend (`CONCERTS`).
5. Other places from the lists (`OTHER`).
6. What to order (`ORDER`): at least local dishes, things to nibble, wines and something to toast with.
7. Books for the trip (`BOOKS`): at least 5.
8. Useful phrases (`PHRASES`).
9. Fun facts (`FACTS`): at least 8.

- HOSTS: `[name, Maps search, what it is and whether it's in the plan, category]`.
- CONCERTS: `[day, "Artist at Venue", Maps search, what it is, where it is, time and price]`.
- EVT and DISH: `{emoji, label, set: [place names]}` for the event marker and the dish marker; leave `set` empty if not used.
- Each day: `{id, label, note, wx: that day's weather emoji, stops}`.
- Each stop: `[time, name, Maps search ("" if none), what to do, source, alt (1 if it's an alternative to the last non-alternative stop), touristy (1/0), booking ("Online ticket" / "Book a table" / ""), category, outdoors (1/0)]`.
- WEB, BOOK and WIKI: `{"Place name": "https://…"}` with the checked official site, booking page and Wikipedia article.
- BOOKS: `[title, "Author · year", why it fits, original title, prize or ""]`.
- AREA: `[[label, text], …]`.
- Each place in OTHER: `[name, what it is, source, touristy (1/0), why it didn't make it in or its drawbacks, category]`.
- ORDER: `[{t: "row title", items: [[name, one line], …]}, …]`.
- PHRASES and FACTS: `[{t: "group title" or "", items: [[phrase or title, explanation], …]}, …]`.

```html
<title>Weekend in CITY</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Source+Serif+4:opsz,wght@8..60,600;8..60,700&family=Inter:wght@400;500;600&display=swap">
<style>
:root{
  --bg:#f7f7f5; --surface:#ffffff; --fg:#1b1b1a; --muted:#6d6c68; --line:#e4e3df;
  --accent:#c98b00; --accent-soft:#f6ecd2;
  --display:"Source Serif 4", Georgia, "Times New Roman", serif;
  --body:"Inter", system-ui, -apple-system, "Segoe UI", sans-serif;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#141413; --surface:#1d1d1b; --fg:#eeede9; --muted:#9e9c96; --line:#2f2e2b;
    --accent:#e8b23a; --accent-soft:#3a3020; color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#141413; --surface:#1d1d1b; --fg:#eeede9; --muted:#9e9c96; --line:#2f2e2b;
  --accent:#e8b23a; --accent-soft:#3a3020; color-scheme:dark;
}
*{box-sizing:border-box}
body{background:var(--bg);color:var(--fg);font-family:var(--body);font-size:15px;line-height:1.45}
.wrap{max-width:640px;margin:0 auto;padding-block:28px 48px;
  padding-left:max(16px, env(safe-area-inset-left, 0px));padding-right:max(16px, env(safe-area-inset-right, 0px))}
header h1{font-family:var(--display);font-weight:600;font-size:2.1rem;line-height:1.1;margin:0;text-wrap:balance}
.sub{color:var(--muted);margin:6px 0 0;font-size:.9rem}
.sub a{color:inherit}
.legend{display:flex;flex-wrap:wrap;gap:6px 14px;margin:16px 0 0;font-size:.8rem;color:var(--muted)}
.legend span{display:inline-flex;align-items:center;gap:6px}
.tabs{display:flex;gap:4px;margin:24px 0 8px;border-bottom:1px solid var(--line);overflow-x:auto}
.tab{appearance:none;background:none;border:0;padding:10px 14px 9px;font:inherit;font-weight:500;color:var(--muted);
  cursor:pointer;border-bottom:2px solid transparent;margin-bottom:-1px;white-space:nowrap}
.tab[aria-selected="true"]{color:var(--fg);border-bottom-color:var(--accent)}
.tab:focus-visible{outline:2px solid var(--accent);outline-offset:2px;border-radius:4px}
.daynote{color:var(--muted);font-size:.85rem;margin:12px 0 4px}
.stops{list-style:none;margin:0;padding:0;display:block}
.stop{display:grid;grid-template-columns:58px 1fr;gap:12px;padding:12px 0;border-bottom:1px solid var(--line)}
.stop.one{grid-template-columns:1fr}
.stop:last-child{border-bottom:0}
.time{font-variant-numeric:tabular-nums;color:var(--muted);font-size:.82rem;padding-top:2px}
.body{min-width:0}
.cat{font-size:.66rem;font-weight:600;letter-spacing:.07em;text-transform:uppercase;color:var(--muted);margin-bottom:2px}
.name > :first-child{font-family:var(--display);font-size:1.06rem;font-weight:600;letter-spacing:-.005em}
.name{display:flex;flex-wrap:wrap;align-items:baseline;gap:4px 8px}
.name a{color:var(--fg);font-weight:600;text-decoration:none}
.name > :first-child{font-family:var(--display);font-size:1.06rem;font-weight:600;letter-spacing:-.005em}
.name a:hover{text-decoration:underline;text-decoration-color:var(--accent);text-underline-offset:3px}
.what{margin:3px 0 0;color:var(--muted);font-size:.88rem}
.what.why{color:var(--fg);opacity:.85}
.src{font-size:.68rem;font-weight:600;letter-spacing:.04em;text-transform:uppercase;padding:2px 7px;border-radius:99px;
  border:1px solid var(--line);color:var(--muted);white-space:nowrap}
.src.hi{background:var(--accent-soft);border-color:transparent;color:var(--fg)}
.res{font-size:.68rem;font-weight:600;padding:2px 7px;border-radius:4px;background:var(--fg);color:var(--bg);white-space:nowrap}
details{margin-top:28px;border-top:1px solid var(--line);padding-top:14px}
summary{cursor:pointer;font-family:var(--display);font-weight:600;font-size:1.25rem;list-style:none}
summary::-webkit-details-marker{display:none}
summary::after{content:"+";float:right;font-family:var(--body);font-weight:400;color:var(--muted)}
details[open] summary::after{content:"–"}
details ul{margin:10px 0 0;padding:0;list-style:none;display:grid;gap:8px;font-size:.9rem}
details li{min-width:0}
details a{color:var(--fg)}
details .k{font-weight:600}
details .m{color:var(--muted)}
h3{font-size:.75rem;letter-spacing:.06em;text-transform:uppercase;color:var(--muted);margin:16px 0 0;font-weight:600}
details.alts{margin:6px 0 0;border:0;padding:0}
details.alts summary{font-family:var(--body);font-size:.8rem;font-weight:500;color:var(--muted);display:inline-flex;gap:6px;align-items:center;max-width:100%}
details.alts summary::after{content:none}
details.alts summary::before{content:"›";display:inline-block;width:.7em;font-size:1.05rem;line-height:1;transition:transform .15s}
details.alts[open] summary::before{transform:rotate(90deg)}
@media (prefers-reduced-motion: reduce){details.alts summary::before{transition:none}}
details.alts summary:focus-visible{outline:2px solid var(--accent);outline-offset:2px;border-radius:4px}
.altnames{overflow:hidden;text-overflow:ellipsis;white-space:nowrap;min-width:0}
.altlist{list-style:none;margin:8px 0 0;padding:0 0 0 10px;border-left:2px dotted var(--line);display:grid;gap:8px}
.altlist .name a{font-weight:500}
.rail{display:flex;gap:10px;overflow-x:auto;scroll-snap-type:x mandatory;padding:8px 2px 12px;margin-top:4px;scrollbar-width:thin}
.rail:focus-visible{outline:2px solid var(--accent);outline-offset:2px;border-radius:8px}
.card{flex:0 0 70%;max-width:230px;scroll-snap-align:start;background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:14px;display:flex;flex-direction:column;gap:6px}
.card h4{font-family:var(--display);font-weight:600;font-size:1.1rem;line-height:1.15;margin:0;text-wrap:balance}
.card p{margin:0;font-size:.84rem;color:var(--muted);flex:1}
.card a{font-size:.78rem;color:var(--fg);text-decoration:underline;text-decoration-color:var(--accent);text-underline-offset:3px}
.card p.by{flex:0;font-size:.74rem;font-weight:600;letter-spacing:.04em;text-transform:uppercase}
.card p.prize{flex:0;font-size:.76rem;font-weight:600;color:var(--fg);background:var(--accent-soft);border-radius:6px;padding:4px 7px}
.trip{list-style:none;margin:12px 0 0;padding:0;display:grid;gap:8px;font-size:.88rem;color:var(--muted)}
.trip li{display:grid;grid-template-columns:6.5em 1fr;gap:8px;min-width:0}
.trip .tk{font-weight:600;color:var(--fg)}
.trip a{color:var(--fg);text-decoration:underline;text-decoration-color:var(--accent);text-underline-offset:3px}
.wx{display:grid;grid-auto-flow:column;grid-auto-columns:minmax(96px,1fr);gap:8px;margin:14px 0 0;overflow-x:auto;scroll-snap-type:x mandatory}
.wxd{scroll-snap-align:start}
.wxd{display:grid;gap:1px;padding:10px;border:1px solid var(--line);border-radius:10px;background:var(--surface);font-size:.84rem;font-variant-numeric:tabular-nums}
.wxd .wxi{font-size:1.3rem;line-height:1.2}
.wxd .m{color:var(--muted);font-size:.76rem}
.wxnote{margin:6px 0 0;font-size:.76rem;color:var(--muted)}
.wxnote a{color:var(--muted);text-underline-offset:3px}
.links{margin:4px 0 0;font-size:.78rem;display:flex;gap:12px;flex-wrap:wrap}
.links a{color:var(--muted);text-decoration:underline;text-decoration-color:var(--line);text-underline-offset:3px}
.links a:hover{color:var(--fg);text-decoration-color:var(--accent)}
.name a.res{color:var(--bg);font-weight:600;text-decoration:none}
.name a.res:hover{text-decoration:none;opacity:.85}
.lang{float:right;display:flex;gap:2px;font-size:.78rem;font-weight:600}
.lang button{appearance:none;background:none;border:1px solid transparent;border-radius:99px;padding:3px 8px;font:inherit;color:var(--muted);cursor:pointer}
.lang button[aria-pressed="true"]{border-color:var(--line);color:var(--fg)}
.lang button:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
</style>

<div class="wrap">
  <header>
    <!-- Only if the page has more than one language: -->
    <div class="lang" role="group" aria-label="Language"><button data-lang="es" aria-pressed="true">ES</button><button data-lang="en" aria-pressed="false">EN</button></div>
    <h1>Weekend in CITY</h1>
    <ul class="trip">
      <li><span class="tk">Stay</span><span><a href="MAPS_STAY" target="_blank" rel="noopener">ADDRESS</a></span></li>
      <li><span class="tk">Outbound</span><span>OUT_DATE · <a href="https://www.google.com/search?q=FLIGHT+flight+status" target="_blank" rel="noopener">FLIGHT</a> · IATA HH:MM</span></li>
      <li><span class="tk">Return</span><span>RETURN_DATE · <a href="https://www.google.com/search?q=FLIGHT+flight+status" target="_blank" rel="noopener">FLIGHT</a> · IATA HH:MM</span></li>
    </ul>
    <div class="wx" aria-label="Weather forecast">
      <div class="wxd"><span class="wxi">☁️</span><b>DAY 1</b><span>4–9 °C</span><span class="m">Cloudy, 15% rain</span></div>
      <div class="wxd"><span class="wxi">☀️</span><b>DAY 2</b><span>1–9 °C</span><span class="m">Clear, 0% rain</span></div>
      <div class="wxd"><span class="wxi">☀️</span><b>DAY 3</b><span>1–9 °C</span><span class="m">Clear, 0% rain</span></div>
    </div>
    <p class="wxnote">Forecast from DATE. <a href="https://www.google.com/search?q=weather+CITY" target="_blank" rel="noopener">Today's forecast ↗</a></p>
    <div class="legend" id="legend"></div>
  </header>
  <div class="tabs" role="tablist" aria-label="Days" id="tabs"></div>
  <div id="panels"></div>
  <details>
    <summary>Your area and getting there</summary>
    <div id="area"></div>
  </details>
  <details id="hosts-box">
    <summary>What the hosts recommend</summary>
    <ul id="hosts" class="stops"></ul>
  </details>
  <details>
    <summary>Concerts this weekend</summary>
    <p class="daynote">The big ones may be sold out.</p>
    <ul id="concerts" class="stops"></ul>
  </details>
  <details>
    <summary>Other places from the lists</summary>
    <ul id="other" class="stops"></ul>
  </details>
  <details>
    <summary>What to order</summary>
    <p class="daynote">Swipe each row to see more.</p>
    <div id="order"></div>
  </details>
  <details>
    <summary>Books for the trip</summary>
    <p class="daynote">Novels and comics linked to CITY. Swipe to see more.</p>
    <div class="rail" tabindex="0" aria-label="Books" id="books"></div>
  </details>
  <details>
    <summary>Useful phrases</summary>
    <div id="phrases"></div>
  </details>
  <details>
    <summary>Fun facts</summary>
    <div id="facts"></div>
  </details>
</div>

<script>
const CITY = "City";
const SOURCES = ["Friend 1", "Friend 2", "Claude"];
const HIGHLIGHT = "Friend 2";
const DAYS = [
  {id:"friday", label:"Friday", note:"…", wx:"☁️", stops:[
    ["12:00","Leave home","","Your home city time. Route to the airport and buffer.","Claude",0,0,"","Transport",0],
    ["18:30","Walk","Walk","What to see; opening hours.","Friend 1",0,0,"","Walk",1],
    ["18:30","Indoor place","Indoor place","If it rains: nearby alternative; opening hours.","Claude",1,0,"","Shop",0],
    ["Dinner","Place","Place","What to order; opening hours.","Friend 1",0,0,"Book a table","Dinner",0],
    ["Dinner","Alternative 1","Alternative 1","What to order.","Friend 2",1,0,"","Apericena",0],
    ["Dinner","Alternative 2","Alternative 2","What to order.","Claude",1,0,"","Wine bar",0]
  ]}
];
const AREA = [
  ["Neighbourhood:","between X and Y; what it's like."],
  ["5 min on foot:","Place, what it is; Place, what it is."],
  ["10 min on foot:","Place, what it is."],
  ["Metro:","stations and lines."],
  ["From the airport:","taxi (apps, price, time); public transport (whether you need to change)."]
];
const HOSTS = [
  ["Place","Place search","What it is. In the plan as a Sunday breakfast option.","Breakfast"]
];
const CONCERTS = [
  ["Sat","Artist at Venue","Venue","What kind of music.","10 min on foot from home.","21:00, from €30."]
];
const EVT = {emoji:"", label:"event name", set:[]};
const DISH = {emoji:"", label:"dish", set:[]};
const OTHER = [
  ["Place","What it is","Friend 1",0,"Why it didn't make it in.","Museum"],
  ["Outlet","Which brands it has","Claude",0,"Its drawbacks: distance, how to get there, whether brands have their own stores.","Outlet"]
];
const ORDER = [
  {t:"Local dishes", items:[["Dish","What it is and how to order it."]]},
  {t:"White wines", items:[["Wine","Why you'll like it."]]}
];
const BOOKS = [
  ["Title","Author · year","Why it fits the trip.","Original title","🏆 Prize and year"]
];
const WEB = {"Place":"https://official-site"};
const BOOK = {"Place":"https://booking-page"};
const WIKI = {"Place":"https://en.wikipedia.org/wiki/Article_that_exists"};
const PHRASES = [
  {t:"Local slang", items:[["Expression","What it means."]]},
  {t:"Sayings", items:[["Saying","What it means."]]}
];
const FACTS = [
  {t:"", items:[["Short title","The story in one or two sentences."]]}
];

const M = q => "https://www.google.com/maps/search/?api=1&query=" + encodeURIComponent(q + " " + CITY);
const esc = s => String(s).replace(/&/g,"&amp;").replace(/</g,"&lt;");
const chip = s => `<span class="src${s.includes(HIGHLIGHT)?" hi":""}">${esc(s.replace(" and ","+"))}</span>`;
const resB = (r,n) => !r ? "" : BOOK[n] ? `<a class="res" href="${BOOK[n]}" target="_blank" rel="noopener">Book ↗</a>` : `<span class="res">Book</span>`;
const catB = c => c ? `<div class="cat">${esc(c)}</div>` : "";
const links = n => { const p = [];
  if (WEB[n]) p.push(`<a href="${WEB[n]}" target="_blank" rel="noopener">Web ↗</a>`);
  if (WIKI[n]) p.push(`<a href="${WIKI[n]}" target="_blank" rel="noopener">Wikipedia ↗</a>`);
  return p.length ? `<p class="links">${p.join("")}</p>` : ""; };
let WXNOW = "";
const nameHtml = (n,q,tur,out) => { const label = esc(n) + (tur?" 📸":"") + (out?" "+WXNOW:"") + (EVT.set.includes(n)?" "+EVT.emoji:"") + (DISH.set.includes(n)?" "+DISH.emoji:"");
  return q ? `<a href="${M(q)}" target="_blank" rel="noopener">${label}</a>` : `<span style="font-weight:600">${label}</span>`; };

document.getElementById("legend").innerHTML =
  `<span>${SOURCES.map(chip).join("")}</span><span>📸 touristy</span>` +
  (EVT.set.length ? `<span>${EVT.emoji} ${esc(EVT.label)}</span>` : "") +
  (DISH.set.length ? `<span>${DISH.emoji} ${esc(DISH.label)}</span>` : "") +
  `<span>☀️☁️🌧️ outdoors</span><span><span class="res">Book</span></span>`;

document.getElementById("tabs").innerHTML = DAYS.map(d =>
  `<button class="tab" role="tab" id="tab-${d.id}" aria-controls="${d.id}" data-day="${d.id}">${esc(d.label)}</button>`).join("");
document.getElementById("panels").innerHTML = DAYS.map(d => {
  WXNOW = d.wx || "";
  const groups = [];
  for (const s of d.stops) { if (s[5] && groups.length) groups[groups.length-1].alts.push(s); else groups.push({main:s, alts:[]}); }
  const items = groups.map(({main:[t,n,q,w,s,,tur,res,c,out], alts}) => {
    const altHtml = alts.length ? `<details class="alts"><summary><span class="altnames">${alts.length>1?"More options":"Another option"}: ${alts.map(a => esc(a[1])).join(", ")}</span></summary><ul class="altlist">${
      alts.map(([,an,aq,aw,as,,at,ar,ac,ao]) => `<li>${catB(ac)}<div class="name">${nameHtml(an,aq,at,ao)}${chip(as)}${resB(ar,an)}</div><p class="what">${esc(aw)}</p>${links(an)}</li>`).join("")}</ul></details>` : "";
    return `<li class="stop"><div class="time">${esc(t)}</div><div class="body">${catB(c)}<div class="name">${nameHtml(n,q,tur,out)}${chip(s)}${resB(res,n)}</div><p class="what">${esc(w)}</p>${links(n)}${altHtml}</div></li>`;
  }).join("");
  return `<section id="${d.id}" role="tabpanel" aria-labelledby="tab-${d.id}" hidden><p class="daynote">${esc(d.note)}</p><ol class="stops">${items}</ol></section>`;
}).join("");

const listHtml = groups => groups.map(g =>
  `${g.t ? `<h3>${esc(g.t)}</h3>` : ""}<ul>${g.items.map(([k,m]) => `<li><span class="k">${esc(k)}</span> <span class="m">${esc(m)}</span></li>`).join("")}</ul>`).join("");
document.getElementById("area").innerHTML = listHtml([{t:"", items:AREA}]);

if (HOSTS.length) document.getElementById("hosts").innerHTML = HOSTS.map(([n,q,w,c]) =>
  `<li class="stop one"><div class="body">${catB(c)}<div class="name"><a href="${M(q)}" target="_blank" rel="noopener">${esc(n)}</a>${chip("Host")}</div><p class="what">${esc(w)}</p></div></li>`).join("");
else document.getElementById("hosts-box").hidden = true;

document.getElementById("concerts").innerHTML = CONCERTS.length ? CONCERTS.map(([d,n,q,w,where,tp]) =>
  `<li class="stop one"><div class="body">${catB("Concert · " + d)}<div class="name"><a href="${M(q)}" target="_blank" rel="noopener">${esc(n)}</a></div><p class="what">${esc(w)} ${esc(where)} ${esc(tp)}</p><p class="links"><a href="https://www.google.com/search?q=${encodeURIComponent(n + " " + CITY + " tickets")}" target="_blank" rel="noopener">Tickets ↗</a></p></div></li>`).join("")
  : `<li class="stop one"><p class="what">No concerts found for these nights.</p></li>`;

document.getElementById("other").innerHTML = OTHER.map(([n,w,s,tur,why,c]) =>
  `<li class="stop one"><div class="body">${catB(c)}<div class="name"><a href="${M(n)}" target="_blank" rel="noopener">${esc(n)}${tur?" 📸":""}</a>${chip(s)}</div><p class="what">${esc(w)}</p><p class="what why">${esc(why)}</p>${links(n)}</div></li>`).join("");

document.getElementById("order").innerHTML = ORDER.map(g =>
  `<h3>${esc(g.t)}</h3><div class="rail" tabindex="0" aria-label="${esc(g.t)}">${g.items.map(([n,d]) =>
    `<article class="card"><h4>${esc(n)}</h4><p>${esc(d)}</p><a href="https://www.google.com/search?tbm=isch&q=${encodeURIComponent(n)}" target="_blank" rel="noopener">See photos ↗</a></article>`).join("")}</div>`).join("");

document.getElementById("books").innerHTML = BOOKS.map(([t,a,d,w,pr]) =>
  `<article class="card"><h4>${esc(t)}</h4><p class="by">${esc(a)}</p>${pr ? `<p class="prize">${esc(pr)}</p>` : ""}<p>${esc(d)}</p><a href="https://www.goodreads.com/search?q=${encodeURIComponent(w + " " + a.split(" · ")[0])}" target="_blank" rel="noopener">See on Goodreads ↗</a></article>`).join("");

document.getElementById("phrases").innerHTML = listHtml(PHRASES);
document.getElementById("facts").innerHTML = listHtml(FACTS);

const tabs = [...document.querySelectorAll(".tab")];
function show(day){
  if (!DAYS.some(d => d.id === day)) day = DAYS[0].id;
  tabs.forEach(t => { const on = t.dataset.day === day; t.setAttribute("aria-selected", on); t.tabIndex = on ? 0 : -1;
    document.getElementById(t.dataset.day).hidden = !on; });
  try { localStorage.setItem("day", day); } catch(e) {}
}
tabs.forEach(t => t.addEventListener("click", () => show(t.dataset.day)));
let start = DAYS[0].id; try { start = localStorage.getItem("day") || start; } catch(e) {}
show(start);
</script>
```