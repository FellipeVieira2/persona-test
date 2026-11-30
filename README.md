# persona-test

**Test your app the way your real users will use it.** A [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that finds every type of user in your code, turns them into realistic personas, opens your app in a real browser as each of them and tells you exactly where they get stuck, what they didn't understand and what to fix first.

> You know where every button is. Your customer doesn't. persona-test is the customer.

## What it does

1. **Understands your product first.** It maps what the software does, the business segments it serves, its modules (POS, tables, kitchen, delivery, online store, booking...) and **every channel through which a customer can buy or book** (website, QR code at the table, counter, waiter, phone, marketplaces...). Every channel gets an end-to-end test, from the customer's first tap to the business finishing the order. The map is saved as **`product-map.md`** and quickly re-checked on every run: when your product adds a new segment, module or channel (say you started with pizzerias and later added butcher shops), the skill updates the map and adds the personas and tasks it now needs.
2. **Finds every side of your product in the code.** A barbershop app isn't used only by the owner: the client booking a haircut is a user too. persona-test reads roles, routes, signup flows, emails and public pages to list **all** user types (owners, staff, end customers, admins...).
   - **Your customer's customer is never forgotten.** If you sell a digital menu, online store or booking system to businesses, the person buying on *their* site is a mandatory persona, tested end to end on a phone: find the product, options, cart, checkout, payment, order tracking, and the business receiving it.
3. **Researches those people** on the web (reviews of similar apps, forums, communities, public data) so the personas are grounded, not invented, with sources.
4. **Saves a `personas.md` file in your project** and **reuses the same personas on every run**, so you can compare results release after release. Ask it to redo the personas whenever you want.
5. **Uses your analytics (optional).** Connect Google Analytics 4 (or PostHog, Mixpanel, Amplitude, Hotjar, Clarity) and it pulls device mix, top pages, funnel drop-offs, rage clicks and site searches to choose what to test and to confirm findings with real data.
6. **Tests in a real browser as each persona**, at their screen size, using only what the screen shows (no peeking at the code), thinking aloud in their voice.
7. **Delivers a polished, animated HTML report**, in the language you talk to Claude in:
   - the main finding and key numbers,
   - a results matrix: who completed which task (alone / with help / gave up),
   - **in their own words**: what each persona liked, disliked, didn't understand, and their tips from their own trade,
   - findings with screenshots, quotes and real-data notes,
   - prioritized fixes (Blocker > Confusing > Polish) and a **fix plan in phases**,
   - **progress across runs**: the same report page is updated on every test run, with a bar per run and each finding marked new, still open, fixed (with before/after screenshots) or came back.
8. **Fixes and retests (optional).** If you allow it, it fixes the clear issues, retests as the same personas and shows before/after. It always asks before deploying.

👉 Open [`skills/persona-test/assets/report-template.html`](skills/persona-test/assets/report-template.html) in your browser to see a sample report.

## Install

### Claude Code (plugin marketplace)

```bash
/plugin marketplace add FellipeVieira2/persona-test
/plugin install persona-test@persona-test
```

### Claude Code (manual)

```bash
git clone https://github.com/FellipeVieira2/persona-test.git
cp -r persona-test/skills/persona-test ~/.claude/skills/          # all projects
# or: mkdir -p .claude/skills && cp -r persona-test/skills/persona-test .claude/skills/   # this project only
```

### Claude.ai / Claude Desktop

1. Zip the skill folder: `cd skills && zip -r persona-test.zip persona-test`
2. **Settings → Capabilities → Skills → Upload skill** and pick the ZIP (code execution must be on).

## Use it

Just ask:

```
Run a persona test on http://localhost:3000
```

```
Test the booking flow on staging as our real users. Use our Google Analytics data.
```

```
Redo the personas and test the checkout again.
```

Works best with a browser tool (Claude in Chrome, Playwright or Claude's built-in browser) and a **demo or staging environment**. It never deletes data, never makes real payments and never sends real messages.

## What's inside

```
skills/persona-test/
  SKILL.md                        # the workflow
  references/product-map-template.md  # format of product-map.md
  references/persona-template.md  # format of personas.md
  references/analytics.md         # how to use GA4 & other analytics
  references/report-template.md   # Markdown version of the report
  assets/report-template.html     # animated HTML report (data-driven, translatable)
  examples/example-report.md      # sample report in Markdown
```

## Contributing

Issues and pull requests are welcome: new report sections, analytics sources, translations of the report UI.

## License

[MIT](LICENSE)
