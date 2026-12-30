---
name: read-test-results
description: Interpret email A/B, split or holdout test results and decide whether a difference is real. Use when someone asks if a variant won, whether a lift is significant, when to stop a test, or why results changed from last week, for Klaviyo or any email platform.
---

# Reading email test results

The goal is an honest call: winner, loser, or "not enough evidence yet". Most mistakes come from reading noise as a result.

## 1. Check the data before the numbers

- **Assignment balance:** arm sizes should match their intended weights. For a fixed split, investigate large mismatches before drawing conclusions. For adaptive allocation, use assignment probabilities over time and the test’s supported analysis.
- **Unassigned people:** anyone who reached the email without a group is missing from the result. Count them.
- **Maturity:** count only people whose full measurement window has passed. Including people who entered yesterday biases toward arms that convert faster.
- **Same population:** if traffic shares changed during the test, compare arms within the same enrollment periods, or pooled averages mislead.

## 2. Use the right comparison

Use these comparisons only for fixed, independent groups at the planned analysis time. For adaptive tests or repeated looks, use the method appropriate to the design and disclose when it is unavailable.

- **Conversion (yes/no):** a chi-square test across arms when expected counts are sufficient.
- **Revenue or profit per person:** Welch's t-test on per-person values, zeros included. Do not compare only buyers.
- **Big orders:** a few large orders can decide a money metric. Cap per-person values at the 99th percentile of non-zero values (winsorize, do not drop) and check whether the call changes. If it does, the result rests on a handful of orders.

With three or more arms, first ask whether any arm differs at all (an omnibus test across every arm). Picking the best of several arms and testing it against control overstates its significance. With six identical arms, one will look like a winner surprisingly often.

## 3. Avoid the two classic traps

- **Peeking:** checking every day and stopping the first time p < 0.05 produces false winners far more often than 5%. Decide the run time in advance, or use a method built for repeated looks.
- **Open rate:** Apple Mail Privacy Protection inflates opens, so an open-rate "win" says little about money.

## 4. Holdouts

A holdout arm gets no email, so click- or open-based attribution gives it zero revenue by definition. Compare all orders by everyone assigned to each arm in the window. The difference estimates incremental value when assignment and follow-up are comparable. Include uncertainty.

## 5. Say what you found

For each arm, report the available sample size, outcome per assigned person, lift against control and uncertainty. Identify any missing measures. State one conclusion.

- **Winner:** the difference is significant on the pre-agreed metric and holds with outliers capped.
- **No detectable difference:** say how large a difference the test could have detected. "No difference" from a small test is not proof of equality.
- **Keep running:** with an estimate of how much longer.

Flag material harm. Keep analysis read-only unless the person explicitly asks to change traffic.

## With the Zaymo connector

Select the store and use `listTests` to distinguish test types. For a flow A/B test, use `flow_ab_results`. For an LTV experiment, start with `summarizeExperiment` when available. Check evidence behind prior learnings. For detail or fallback, use `getLtvTest` for the design, `ltv_results` for measured rewards and `ltv_runs` for allocation history when needed. Check the metric direction, measurement window, snapshot date and stale flag. An unchanged split says nothing about who won. Fixed weights can stay the same throughout a test.

Separate observed results from earlier interpretations. Cite the test and date for each claim, label incomplete cohorts and withhold a verdict when the evidence is stale or too sparse.
