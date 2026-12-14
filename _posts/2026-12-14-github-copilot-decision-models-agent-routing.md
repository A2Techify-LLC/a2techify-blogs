---
layout: post
title: "GitHub Copilot Decision Models: Faster Routing for Agent Workflows"
date: 2026-12-14 01:08:00 -0600
categories: [ai, engineering]
tags: [copilot, agents, tool-calling]
description: "GitHub Copilot decision models return probabilities for boolean, multiple-choice, and scoring questions. Here is where they fit in agent automation and how to test them safely."
image: "/assets/images/posts/github-copilot-decision-models-agent-routing.png"
---

Most agent workflows do not need a full conversational turn for every choice. They need a small answer: Is this issue urgent? Which queue should receive it? Is the proposed tool call risky enough to require approval?

GitHub added decision models to Copilot for exactly that layer. The public preview exposes structured boolean, multiple-choice, and scoring questions with probabilities for each answer. The Copilot SDK can evaluate up to 32 questions against shared context in one request, while Copilot CLI can run a boolean or choice decision headlessly from a script.

The useful change is not another general-purpose model. It is a narrower interface that makes routing decisions easier to parse, threshold, test, and audit.

<!--more-->

## What Changed

On December 12, GitHub announced decision-model access across the Copilot SDK and Copilot clients.

There are two programmatic paths:

- **Copilot SDK:** call the `decisions.ask` RPC and use `models.list` to discover available decision models. One request can contain as many as 32 questions over the same context.
- **Copilot CLI:** combine a non-interactive prompt with `--decision boolean` or `--decision choice`. Context can arrive through standard input, and JSON output is available for scripts.

GitHub names `gpt-6-luna-decisions` and `microsoft-decision-1-1` as examples in the preview. These models do not appear in the interactive model picker. GitHub says the feature is available across all Copilot plans for programmatic and headless use.

## Why We Are Paying Attention

An agent loop is useful when the model must plan, call tools, inspect results, and revise its approach. It is wasteful when the workflow already knows the possible answers.

Consider an intake automation with three stages:

```text
incoming issue
      |
      v
decision: bug, feature, support, or abuse?
      |
      +----> deterministic queue and policy
      |
      v
full agent only when deeper work is needed
```

A structured decision has several operational advantages over asking a chat model to return a word:

- The answer space is explicit.
- Each answer includes a probability that can feed a threshold.
- The caller can separate confident automation from uncertain review.
- Output parsing does not depend on prose or a fragile JSON prompt.
- The decision step can be measured independently from the larger agent workflow.

This is a good fit for routing, escalation, risk scoring, policy gates, and choosing between known tools. It is not a replacement for a full agent when the next action requires open-ended reasoning.

## A Small CLI Test

Update Copilot CLI before trying the preview, then confirm that the installed build exposes the option:

```bash
copilot update
copilot help | rg -n -C 3 -- '--decision'
```

For a boolean decision, the current CLI syntax is:

```bash
copilot \
  -p "Does this report describe a production outage?" \
  --decision boolean \
  --output-format json \
  < incident.txt
```

For classification, repeat `--choice` at least twice:

```bash
copilot \
  -p "Classify this issue" \
  --decision choice \
  --choice bug \
  --choice feature \
  --choice support \
  --choice abuse \
  --output-format json \
  < issue.txt
```

The prompt defines the question. Piped standard input is shared context. Keep the choices mutually understandable and log the returned answer, probabilities, model identifier, prompt version, and final human or system outcome.

This post does not need an example repository. The CLI commands expose the core behavior, and a sample wrapper would mostly duplicate argument parsing that every automation platform already has.

## Turn Probabilities Into A Policy

Do not automate from the winning label alone. Write a policy around confidence and impact.

For example, an issue router might use:

```text
top probability >= 0.90  -> route automatically
0.65 to 0.90             -> suggest a queue for human confirmation
below 0.65                -> leave unclassified and request review
```

Those numbers are only a starting hypothesis. Build a labeled evaluation set from real historical inputs, run the decision step without changing production behavior, and measure precision, recall, abstention rate, and errors by class. Pick thresholds from the cost of each mistake.

An abuse report sent to ordinary support has a different cost from a feature request sent to the bug queue. High-impact actions should keep a human approval step even when the probability is high.

For scoring questions, define what each end of the scale means and test whether the score is stable enough for the intended boundary. A probability is model confidence under the current interface, not proof that the answer is correct.

## Where This Fits In An Agent Architecture

Decision models are most useful before or between expensive agent steps:

1. **Admission:** decide whether an event belongs in the workflow.
2. **Routing:** select a known queue, tool, skill, or specialized agent.
3. **Escalation:** decide whether a human must review the next action.
4. **Verification:** score a generated result against a narrow criterion.

Keep deterministic rules ahead of the model. If a severity field is already authoritative, read it directly. Use a decision model when the input is unstructured and the answer set is constrained, not as a decorative layer over logic the system already knows.

Also keep authorization outside the model. A decision can recommend that a tool should run; it should not grant credentials, bypass an approval policy, or expand the tool's permissions.

## Cost And Operational Notes

- **The feature is a public preview.** Option names, models, limits, response fields, and availability can change. Pin and test the CLI or SDK version used by production automation.
- **Copilot access is still part of the dependency.** GitHub says decision models are available across Copilot plans, but teams should verify plan limits, usage accounting, and organization policy before estimating cost.
- **Batch shared context deliberately.** The SDK can ask up to 32 questions over one context, which can reduce repeated context transfer. Do not batch unrelated decisions merely to reach the limit.
- **Treat context as data disclosure.** Minimize secrets and personal data before sending logs, tickets, or incidents to any hosted model. Existing content-exclusion and organization policies still matter.
- **Design for refusal and failure.** The CLI documentation says decision refusals exit with a nonzero status. Timeouts, unavailable models, malformed context, and preview changes should lead to an explicit fallback rather than a silent default.
- **Version the question and choices.** A wording change can alter the output distribution even when the code path stays the same. Keep the prompt beside the evaluation results.
- **Watch calibration drift.** Re-evaluate thresholds when the model version, input population, labels, or business cost changes.

## What We Would Watch Next

The first thing to watch is the stable response contract: probability normalization, refusal details, usage reporting, model version fields, and SDK support across TypeScript, Python, Go, .NET, Java, and Rust.

We would also watch how organization administrators can govern decision models separately from general Copilot agents. Routing calls may look low-risk, but they can influence production queues, approvals, and access paths at high volume.

Most importantly, we would watch real calibration data. A narrower interface is valuable because teams can evaluate it as a component. The strongest implementations will not ask whether a decision model feels smart. They will know how often it is right, when it abstains, and which errors still require a person.

Decision models give agent builders a cleaner primitive for small choices. Use them where the answer space is known, keep the action policy deterministic, and reserve full agents for work that actually needs an agent loop.

## References

- [GitHub Changelog: Decision models in GitHub Copilot](https://github.blog/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/)
- [GitHub Copilot CLI programmatic reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-programmatic-reference)
- [Microsoft Copilot SDK repository](https://github.com/microsoft/copilot-sdk)
