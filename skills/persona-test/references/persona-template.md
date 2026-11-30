# `personas.md` template

Save this file in the project (default: repository root). It is reused on every test run. Only rewrite it when the user asks, or add a persona when a new user type appears in the code.

```markdown
# Personas: <product name>

_Last updated: <date> · Used by the persona-test skill. Reuse these personas on every run._

## Product map

- **What it is / who pays:** <...>
- **Segments supported:** <restaurant, salon, butcher...>
- **Modules:** <POS, tables, kitchen display, delivery, online store, booking, stock, finance...>

### Channel × user matrix

| Channel (how a customer buys/books) | Starts it | Processes it | Manages it | Covered by persona / task |
|---|---|---|---|---|
| <Online store / menu site> | <End customer> | <Kitchen, delivery driver> | <Owner> | <Ana, task 1-4> |
| <QR code at the table> | <End customer> | <Waiter, kitchen> | <Manager> | <...> |
| <Counter / POS> | <Cashier> | <Kitchen> | <Owner> | <...> |
| <Phone / messaging app> | <Attendant> | <...> | <...> | <...> |

## Sides of the product (found in the code)

| User type | What they come to do | Main screens / routes | Frequency | Device |
|---|---|---|---|---|
| <e.g. Shop owner> | <manage schedule, see revenue> | </admin, /schedule> | <daily> | <desktop + phone> |
| <e.g. Client of the shop (end customer)> | <book a haircut> | </book/:shop> | <monthly> | <phone> |

## Usage data (optional)

_Source: <Google Analytics 4 / PostHog / ...>, <date range>_
- <62 % of sessions on phones, top resolution 393x852>
- <Booking funnel: 41 % drop at "choose time">
- <Top site searches: "cancel", "price">

## Persona: <Fictional name>, <age>

- **Side:** <owner / staff / end customer / admin>
- **Role:** <e.g. barbershop owner with 3 chairs>
- **Masters:** <their trade, e.g. "15 years cutting hair, knows every regular by name">
- **Does NOT master:** <technology / management / finance / English terms>
- **Device:** <e.g. 5-year-old Android phone, 360 px wide>
- **Context:** <e.g. checks the schedule between clients, hands busy, loud room>
- **Frequency:** <first time / weekly / all day long>
- **Patience:** <gives up after N failed attempts; calls support / asks someone / abandons>
- **Tasks:**
  1. <task in the persona's own words>
  2. <...>
  3. <...>
- **Success looks like:** <what they need to see to feel the task is done>
- **Sources:** <links to research, analytics figures>

<repeat for every persona: at least one per user type>

## Changelog

- <date>: <what changed and why>
```

## Tips

- Cover every side of the product. If one side only touches a public page (e.g. a booking link), it still gets a persona.
- B2B2C: your customer's customer (the shopper on the merchant's site, the client booking at the salon) is always a persona, tested end to end from discovery to payment and tracking.
- Within each side, include the least comfortable realistic user.
- Tasks are *outcomes* ("get paid for this job"), not UI instructions ("click Invoices > New").
- Keep the same personas across releases so before/after comparisons are fair.
