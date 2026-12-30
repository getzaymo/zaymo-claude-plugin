---
name: email-split-test-design
description: Design an email split test, A/B test or holdout test that will give a trustworthy answer. Use when someone wants to test a discount or offer, subject line, send timing, number of emails, or whether a flow or message earns money at all, in Klaviyo or another email platform.
---

# Email split test design

A test is worth running only if it can change a decision. Most email tests fail before they start: too many arms for the traffic, a metric that does not track money, or a split that leaks.

## 1. Pin down the decision

Use the decision in the request. Ask what would change only when the answer would alter the design. For example, deciding whether to offer a cart discount calls for a no-discount control and a profit or revenue metric.

## 2. Pick the shape

- **Flow test:** the treatment lives inside an existing journey (a different offer in email 2 of abandoned cart). Split inside the flow at the treatment moment.
- **Campaign test:** the treatment is a send to an audience (a win-back offer to lapsed customers). Split the segment and give each group its own campaign.
- **Holdout test:** one group gets nothing at that moment. This is the only way to measure whether an email or flow earns money at all, because attribution windows credit an email for orders that would have happened anyway.

## 3. Choose the metric

Use one fixed window per assigned shopper. Preserve the requested window, metric and allocation. If a choice is missing, propose a window that covers the typical purchase delay and state the assumption.

- **Profit per assigned shopper** when product costs are known, because a bigger discount can win revenue and lose margin.
- **Revenue per assigned shopper** otherwise.
- **Conversion rate** when order values are similar across arms.

Avoid open rate as the primary metric. Apple Mail Privacy Protection can register an open even when the shopper never reads the email. Click rate is acceptable for a pure subject-line or layout question, but say that it does not show money.

Include everyone assigned to each arm, even people who never clicked. A holdout sends nothing, so an attribution model that needs a click or open credits it $0 by construction. Compare holdout and treatment on all orders by assigned people in the window.

## 4. Size it

Fewer arms beat more arms. Each extra arm splits traffic and adds another chance of a fluke winner. As a rule of thumb:

- Under about 300 people a day entering the test: 2 arms, maybe 3.
- A few thousand a day: up to 4 or 5.
- Expect conversion-based tests to need thousands of people per arm to detect a 10 to 15% difference. Money metrics are noisier than conversion, and a few big orders can swing them.

State how long the test must run before anyone reads a result, and agree on that up front.

## 5. Assign cleanly

- Assign each person once and keep them in their group (sticky assignment), written onto their profile, so later emails and other flows can respect it.
- If the same people can enter two related flows (browse and cart abandonment), use one assignment for both, or the arms contaminate each other.
- Every arm, the control included, should route on its own explicit group, so a person without an assignment is visible as an error rather than silently becoming control.
- Assignment by a webhook is asynchronous. Leave a wait of at least 30 minutes between assigning and splitting, or a share of people reach the split before their group is written.

## 6. Write it down

Before launch, record the decision, arms and weights, allocation mode, metric and window, minimum run time, and what result would change the decision. Then hand off to `read-test-results` when data arrives.

## With the Zaymo connector

Resolve the requested organization and use its ID for the whole task. Check testing access there. A tool may be deferred, restricted by the connection or unavailable for this store. Do not infer eligibility from the names visible at startup. Use `listLtvTests` for existing tests and `getKlaviyoIntegrationStatus` before a build. Explain the specific limitation if a check fails.

If available, start a discount design with `planExperiment`. Inspect prior results, coverage, messages and offer eligibility. A request for a recommendation needs no save. Only save a proposal when asked. To change a saved design, look it up in the same store with `getExperimentPlans` and recheck the proposed change. Never reuse another store’s reference.

For advanced designs or when the planner is unavailable, use the design and creation guides via `readGuide`. Find the flows with `ltv_findAbandonmentFlows`, inspect the selected messages with `ltv_surveyFlows`, and check the proposed plan with `ltv_compileTestSpec`. For a design or preview, stop there. Report assumptions, missing evidence, manual steps and any effect on later emails. Preserve a fixed split when requested. An adaptive split changes over time.

Build only when asked. Creating a new coupon for a draft can make it redeemable before launch. Verify any existing offer before reusing it and obtain explicit approval for new live effects. After `ltv_applyTestSpec`, check `ltv_getBuildStatus` and report the draft links and outstanding checks. If the reply is lost, verify the saved state before retrying. Launch only on an explicit request after checking the exact store, draft version, audience, allocation and which original flows change. Give any Zaymo review link to the person for approval. Never approve for them. A review request is still pending. Where available, check `ltv_getLaunchStatus` for the outcome and stop if it is uncertain.
