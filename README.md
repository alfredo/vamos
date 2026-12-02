# Vamos · trip planner skill for Claude

A Claude skill that turns lists of recommendations from friends, hosts and your own screenshots into a compact, mobile-friendly trip itinerary page.

**What the page has**

*The plan, hour by hour*
- One tab per day, with the time of each stop on the left (breakfast, morning, lunch, afternoon, dinner, evening).
- Each stop has a category, the place name linked to Google Maps, who recommended it, a "Book" label if it needs a booking, and one line on what to do there.
- Folded alternatives under each stop: every meal has a main option and two more, and every outdoor stop has two indoor options for rain.
- How to get from each stop to the next ("10 min on foot", "M1 direct").
- Flags for touristy places (📸), events that day, the dish you want to try, and the day's weather on outdoor stops (☀️ ☁️ 🌧️).

*At the top*
- Your stay, outbound and return flights (linked to their status), the weather for each day and a short legend.

*Folded sections below the plan*
- **Your area and getting there**: what's 5 and 10 minutes away, metro, and how to get from the airport.
- **What the hosts recommend**: everything from the Airbnb guide, and where it fits in the plan.
- **Concerts this weekend**: venue, time, price and a tickets link.
- **Other places from the lists**: what didn't fit and why, including outlets.
- **What to order**: swipeable cards with local dishes, things to nibble, wines to your taste and something to toast with.
- **Books for the trip**: novels and comics linked to the destination, with prizes and a Goodreads link.
- **Useful phrases**: local slang, sayings and customs.
- **Fun facts**: short stories about the places and the food.

*Languages*
- Optional language switcher (for example ES · EN), so you can share one link.

**What Claude does before placing anything**
- Checks opening hours at the official source for the specific weekday, including last entry.
- Checks that exhibitions are on, when it gets dark, and how to get between stops.
- Walks through each day with a clock before publishing.

The skill is written in English. The page comes out in the language you write to Claude in.

## Install

**Claude (web, desktop, mobile):** download the `vamos` folder, zip it, and upload the .zip in **Customize > Skills**.

**Claude Code:** copy the `vamos` folder into `.claude/skills/` in your project, or into `~/.claude/skills/` to use it everywhere.

## Use

Ask Claude to plan a trip, for example: "Plan my weekend in Lisbon with these recommendations" and attach the lists or screenshots. Claude asks for anything missing (dates, flights, accommodation, your tastes) in one message, then builds and publishes the page.

## License

MIT, see [LICENSE](LICENSE).
