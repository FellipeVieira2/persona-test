# `product-map.md` template

Save this file in the project (default: repository root). The persona-test skill reads it at the start of every run, checks what changed in the product since the "last checked" date, updates it, and then reconciles `personas.md` with it.

```markdown
# Product map: <product name>

_Last checked: <date> at commit <short sha> · Used by the persona-test skill to choose personas._

## What it is

- **Product:** <one sentence>
- **Who pays:** <e.g. restaurants and shops, monthly plan>
- **Who else uses it:** <staff, the business's own customers, drivers, partners...>

## Segments supported

| Segment | Since | What changes for this segment | Business persona |
|---|---|---|---|
| <Pizzeria> | <date> | <half-and-half flavors, sizes, delivery peak at night> | <Marco> |
| <Butcher shop> | <date> | <sale by weight, cuts, scale, freezer stock> | <Seu Antônio> |

## Modules

| Module | Main screens / routes | Who works in it |
|---|---|---|
| <Point of sale> | </pos> | <Cashier> |
| <Kitchen display> | </kitchen> | <Cook> |
| <Online store> | </:slug> | <End customer> |

## Channels: how the end customer buys or books

| Channel | Starts it | Processes it | Manages it | Covered by persona / task |
|---|---|---|---|---|
| <Online store / menu site, delivery> | <End customer> | <Kitchen, driver> | <Owner> | <Ana, tasks 1-5> |
| <Online store, pickup> | <End customer> | <Counter> | <Owner> | <Ana, task 6> |
| <QR code at the table> | <End customer> | <Waiter, kitchen> | <Manager> | <...> |
| <Counter / POS> | <Cashier> | <Kitchen> | <Owner> | <...> |
| <Waiter at the table> | <Waiter> | <Kitchen, bar> | <Manager> | <...> |
| <Phone / messaging app> | <Attendant> | <...> | <...> | <...> |
| <Marketplace / delivery app> | <End customer, outside> | <Cashier, kitchen> | <Owner> | <...> |

## Gaps

- <segment, module or channel not yet covered by any persona or task>

## Changelog

- <date>: <e.g. added Butcher shop segment (sale by weight); added persona Seu Antônio and an end-customer task buying 1.2 kg of steak>
```

## Tips

- Keep it short and factual: it is read at the start of every run.
- A new segment, module or channel always means checking `personas.md` for a matching persona or task.
- Record the date and commit so the next run can look only at what changed since.
