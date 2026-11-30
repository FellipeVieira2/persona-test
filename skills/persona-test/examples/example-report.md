# Example: usability test of a fictional invoicing app

> This is an illustrative example. The app ("QuickBill"), personas and findings are invented to show the expected format.

- **Environment:** https://demo.quickbill.example (demo workspace)
- **Personas:** Rosa (58, plumber, old Android phone), Daniel (34, office manager, desktop), Mei (27, freelance designer, iPhone)
- **Summary:** 7 of 9 tasks succeeded. Rosa could not send an invoice from her phone because the "Send" button is below the fold behind a sticky footer. Biggest quick win: rename "Line items" to "What you charged for".

## Results at a glance

| Persona | Task | Result | Steps | Attempts | Stuck at |
|---|---|---|---|---|---|
| Rosa | Create an invoice for today's job | ⚠️ with help | 11 | 3 | "Line items", "Net 30" |
| Rosa | Send it to the client | ❌ | — | 3 | Send button hidden on 360 px |
| Rosa | See who hasn't paid | ✅ | 2 | 1 | — |
| Daniel | Add a 10 % discount | ✅ | 5 | 1 | — |
| Daniel | Export last month for the accountant | ⚠️ | 7 | 2 | Export lives under "Settings" |
| Mei | Set her logo and colors | ✅ | 4 | 1 | — |

## Rosa

### Task 2: "Send it to the client"

- **Result:** ❌, gave up after 3 attempts
- **What happened:** On a 360 px screen the sticky "Total" footer covers the "Send" button. Scrolling bounces back. Rosa tapped "Save" and assumed it was sent.
- **Think-aloud:** "I pressed save, so it went to him, right? ... There's no message saying it went."
- **Screenshots:** `screenshots/rosa-task2-send-hidden.png`

## In their own words

### Rosa
- **Liked:** "The Unpaid list on the home screen: I see right away who owes me."
- **Disliked:** "I pressed Save and didn't know if it went to the client."
- **Didn't understand:** "'Line items'? I just fixed a sink." / "'Net 30': is that a discount?"
- **Tips:** "In my trade I bill right after the job, standing in the kitchen. Let me send from the phone with one button." / "Let me save my usual jobs with the price, so I just tap them."

### Daniel
- **Liked:** "Discounts are quick to add."
- **Disliked:** "Export for the accountant is hidden in Settings."
- **Didn't understand:** "Why does the phone field turn red when I paste a number with spaces?"
- **Tips:** "Our accountant asks for the same export every month. A monthly email with it attached would save me an hour."

### Mei
- **Liked:** "Setting my logo and colors was fun and fast."
- **Disliked:** "No message after saving, I thought it was sent."
- **Didn't understand:** "What's the difference between Draft and Pending?"
- **Tips:** "Freelancers send half up front. Let me split an invoice into deposit and final payment."

## What worked well

- The "Unpaid" filter on the home screen: all three personas found it instantly.
- The logo upload preview.

## Prioritized fix list

| # | Priority | Screen | Problem | Suggested fix | Personas |
|---|---|---|---|---|---|
| 1 | Blocker | /invoices/new (mobile) | Send button hidden under sticky footer | Put "Send to client" inside the sticky footer next to the total | Rosa |
| 2 | Blocker | /invoices/new | "Save" gives no feedback; users think it was sent | Toast "Saved as draft — not sent yet" + "Send now" button | Rosa, Mei |
| 3 | Confusing | /invoices/new | "Line items", "Net 30" are jargon | "What you charged for", "Due in 30 days" | Rosa |
| 4 | Confusing | /settings/export | Export hidden in Settings | Add "Export for accountant" to the Reports menu | Daniel |
| 5 | Polish | /clients | Phone field rejects spaces | Accept and normalize spaces/dashes | Rosa |

## Decisions for the product owner

- Should invoices be sent automatically on save for users who never use drafts?
