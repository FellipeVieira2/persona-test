# Using analytics to sharpen the test

Personas built only from code and research are educated guesses. If the product already has users, its analytics show what they **really** do. Use it whenever it is available, and tell the user it can be connected when it isn't.

## How to get the data (pick what exists)

| Source | How Claude can read it |
|---|---|
| **Google Analytics 4** | Google's Analytics MCP server ([googleanalytics/google-analytics-mcp](https://github.com/googleanalytics/google-analytics-mcp)) or the GA4 Data API with a read-only service account (Viewer role on the property). Without either: ask the user for CSV exports of the reports below. |
| PostHog, Mixpanel, Amplitude | Their MCP servers or APIs with a read-only key, or CSV exports. |
| Hotjar, Microsoft Clarity | Heatmaps and session-recording summaries (rage clicks, dead clicks, scroll depth), via export or screenshots the user shares. |
| Search Console | Queries that bring people in = the words users use. |
| Support inbox / chat | Most frequent questions = what the UI fails to explain. |

Always **read-only**. Never pull names, emails, phone numbers or other personal data of real users; aggregated numbers are enough.

## What to pull (last 30-90 days)

1. **Devices and screen resolutions**: share of mobile / desktop / tablet and the top 3 resolutions → set each persona's device and test viewport.
2. **Top pages and landing pages**: what people open most → the tasks that deserve testing.
3. **Funnels**: signup → first key action → payment/booking/checkout; drop-off rate per step → test the worst step first.
4. **Events and clicks**: most and least used buttons; rage/dead clicks; elements clicked that are not links.
5. **Site search terms**: what users type when they can't find something.
6. **Countries, languages, time of day**: language and units of the personas, and the context (e.g. bookings at night on a phone).
7. **New vs. returning users**: how many personas should be first-timers.

## How to use it

- Put a "Usage data" section in `personas.md` with the figures and the date range, and link each persona to the numbers that justify it ("62 % of bookings come from Android phones under 400 px").
- Order the test tasks by real impact (traffic × drop-off).
- In the report, put a short "What the real data says" note next to findings that match a measured drop-off, and flag findings that the data does **not** confirm as hypotheses.
- Re-pull the data on each new test run and note changes in `personas.md`.
