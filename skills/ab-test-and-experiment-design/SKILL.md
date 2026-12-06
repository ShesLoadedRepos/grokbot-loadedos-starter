---
name: A/B test and experiment design
description: Use when planning or reading an A/B test, framing a hypothesis, setting primary and guardrail metrics, or judging sample size, duration, and whether a result is real.
---

# A/B Test and Experiment Design

Design tests that produce valid, actionable results, and write a clean readout when a test ends. Do not launch, pause, or ship a variant on a live site or testing tool without the owner's approval of the exact change.

## Setup

1. What you are trying to improve, the change under consideration, and why (data, research, or a reasoned observation).
2. Baseline conversion rate and traffic to the page or flow. Do not invent these.
3. The smallest improvement worth detecting, timeline, and the testing tool available.
4. Technical risk (flicker, logged-in users, downstream effects).

If traffic is too low to reach a meaningful sample in a reasonable window, say so and recommend a ship-and-watch comparison or a bigger change, rather than a ceremonial test.

## Hypothesis and metrics

Use this frame:

Because [observation], we believe [change] will cause [expected outcome] for [audience]. We will know this is true when [primary metric].

Test one meaningful variable. Tiny tweaks are often undetectable; testing several things at once makes the winner uninterpretable.

- **Primary metric:** the one number used to call the test, tied to the hypothesis and to business value.
- **Secondary metrics:** help explain how or why the change worked.
- **Guardrail metrics:** things that should not get worse (for example refunds, support tickets, activation quality). Plan to stop if a guardrail is significantly worse.

When a change only reaches people who interact with it (a video, calculator, or widget), measuring overall conversion is underpowered. Compare the exposed group with a shared trigger that exists in both arms, or treat engagement plus conversion as directional, not a controlled test.

## Sample size, duration, and traffic

Pre-calculate sample size before launch. Per variant, for 95% confidence (two-sided) and 80% power, relative lift:

| Baseline | 10% lift | 20% lift | 50% lift |
|----------|----------|----------|----------|
| 1% | 160k | 43k | 7.7k |
| 3% | 53k | 14k | 2.5k |
| 5% | 31k | 8.2k | 1.5k |
| 10% | 15k | 3.8k | 690 |

Use a sample-size calculator when the baseline or minimum detectable effect differs. Run long enough to cover a full weekly cycle; do not stop early because a dashboard "looks significant." Peeking and stopping early inflates false positives.

Default to a 50/50 split. Use a conservative or ramped split only when the variant carries real risk. Keep assignment consistent for returning users, and do not add a new traffic source mid-test.

## Pre-launch, during, and readout

Pre-launch: hypothesis written, metrics defined, sample size set, variants QA'd, and tracking verified.

During the test: watch for technical issues and broken assignment. Do not peek to call a winner, edit variants, or extend a finished fixed-horizon test "until it becomes significant."

When reading results: reached sample size? effect size meaningful, with a confidence interval, not just a p-value? secondary metrics consistent? guardrails intact? any planned segment splits (device, new vs returning)? A p-value is not the probability the variant is a true winner. Statistical significance alone does not justify shipping.

| Result | What to do |
|--------|------------|
| Significant winner | Check effect size, uncertainty, and guardrails, then recommend shipping or a follow-up |
| Significant loser | Keep control and record why it failed |
| No significant difference | Report the interval; it may still allow benefit or harm. Do not stretch the test. Plan a new one if needed |
| Mixed or unplanned segments | Label exploratory; confirm in a new test |

Document hypothesis, variants, sample, metrics, decision, and the reusable pattern. Prioritize a backlog with ICE: (Impact + Confidence + Ease) / 3, scoring confidence from evidence, not gut.

## Output

- The hypothesis, audience, variants, and why this is (or is not) worth testing
- Primary, secondary, and guardrail metrics, plus sample size and planned duration
- A pre-launch checklist and, after a test, a readout with intervals, decision, and learnings
- Draft implementation notes for owner approval; nothing goes live from this skill

Source: Adapted from coreyhaines31/marketingskills `ab-testing` (MIT License). https://github.com/coreyhaines31/marketingskills
