---
name: klaviyo-flow-audit
description: Audit Klaviyo flows for lost revenue and customer annoyance. Use when a flow underperforms or drops off, subscribers say they got the same email twice, browse and cart abandonment overlap, re-entry or smart sending settings are in question, or someone is cleaning up or inheriting a Klaviyo account.
---

# Klaviyo flow audit

Most underperforming Klaviyo accounts are not short of flows. They send the wrong flows to the same person, send one message twice, or have a flow that quietly stopped matching anyone. Audit structure first, then evidence, then performance.

## 1. Get the facts

Work from real data, never from what a flow is "supposed" to do.

- Select the requested store. If available, start with `auditFlows` for overlap and exclusion signals and `diagnosePerformance` for comparable periods. Check dates and missing data. A shared trigger alone cannot prove a duplicate send. Keep a requested saved audit separate from current settings.
- For more detail or when those tools are unavailable, follow the pages of `flows_list`, and use `flows_get` with full detail for triggers, filters, re-entry and individual actions. Use `klaviyoReport` for performance. When delivery data is available, compute matched counts inside the store and return only aggregates. State the window, time zone, coverage and missing evidence.
- With another Klaviyo connector, use its flow and reporting tools the same way.
- Without either, ask for: each live flow's trigger and filters, its re-entry setting, the message timeline, and 30 days of per-flow recipients, revenue and unsubscribes. A CSV export is fine.

Exclude transactional messages (order confirmations, shipping updates) from every duplicate check. They are supposed to stack.

## 2. Structural checks

For each live flow, check:

1. **Duplicate trigger.** A shared trigger and filter indicate possible overlap. Verify branches, exclusions and matched deliveries before reporting a duplicate send. A different trigger filter (for example a shipping status split) is legitimate.
2. **Browse and cart overlap.** Browse abandonment, site abandonment, abandoned cart and abandoned checkout can all trigger during one shopping session. Without exclusions a shopper may receive multiple emails in a day. The fix is a flow filter on each lower-intent flow excluding people who reached the higher-intent event since starting the flow (for example browse excludes "Started Checkout since starting this flow").
3. **Re-entry.** A flow that lets people re-enter every few hours re-sends its first message on every trigger. Compare the re-entry window with how often the trigger fires per person.
4. **Smart sending.** Disabling this on marketing flows can allow back-to-back sends. Check it on every message, and check again after any flow was created or cloned through the API, since that path can leave it off.
5. **Dead flows.** When a live flow shows zero recipients, verify data freshness and eligibility before diagnosing a trigger, filter or integration issue.
6. **Draft leftovers.** Setting a whole flow live through the API turns every draft action in it live too. Look for half-built branches that started sending.

## 3. Evidence checks

Verify possible collisions using send history. Where authorized, aggregate these counts over 30 days without returning individual profiles.

- **Same message re-sent** to one profile within 24 hours.
- **Two flows, same trigger,** both sending to one profile within 24 hours.
- **Back to back:** any two marketing emails to one profile within an hour (a signal to investigate).

Report both counts and rates with denominators. Flag small samples and distinguish confirmed sends from configuration risks.

Before blaming the customer's setup, check whether one of the flows is a test copy someone built (a cloned flow running next to its source sends both).

## 4. Performance

Check revenue per recipient and unsubscribe rate. Apple Mail Privacy Protection can inflate opens. Compare equal, complete periods for the same flow and store. Use only authorized data.

If revenue per recipient falls while recipients stay flat, check content, offer, audience mix and attribution. For falling volume, check triggers, filters and list growth. Treat these explanations as hypotheses until the evidence supports them.

## 5. Report

Give a short table with the flow, finding, people affected over 30 days and recommended fix. Sort by verified impact and mark unknown counts. Changes to live flows can affect customers immediately. Only make changes that the person explicitly authorized.

When a fix is a judgment call (does this offer help or just give margin away?), say that it should be tested rather than guessed, and hand off to the `email-split-test-design` skill.
