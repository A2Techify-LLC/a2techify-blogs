---
layout: post
title: "GitHub Copilot for JetBrains Adds Scheduled Automations—and a Remote-Access Setting to Review"
date: 2026-12-24 17:44:00 -0600
categories: [ai, engineering]
tags: [copilot, agents, scheduling, mcp, security]
description: "GitHub Copilot for JetBrains can now schedule automations with cron, accept MCP elicitation, and start sessions across remote connections. Here is what to test before enabling it for a team."
image: "/assets/images/posts/github-copilot-jetbrains-scheduled-automations.png"
---

GitHub has added cron-triggered automations to the GitHub Copilot plugin for JetBrains IDEs. The same update also adds MCP elicitation, better tool-approval feedback, and the ability to start Copilot sessions from either side of a remote connection.

Scheduling is the obvious headline. The operationally important detail is remote access: when remote access is enabled, other Copilot clients can start sessions on your computer if the remote host permits it. GitHub says the **Allow creating new sessions** setting is on by default.

That combination moves Copilot closer to an unattended development worker. It also means teams should treat the plugin as an execution surface with a schedule, permissions, network reach, and a machine boundary—not only as an editor assistant.

<!--more-->

## What Changed

The December 24 JetBrains plugin update includes several related changes:

- automations can run on a cron schedule and active runs can be stopped from their run details;
- a chat can start directly in a connected remote environment, and another Copilot client can start a session on the local computer when remote access allows it;
- MCP elicitation requests appear in chat as a form or browser link, so an MCP server can request more information during a tool call;
- a denied tool request can include a comment, and the proposed command can be copied for review;
- internal hosts can be excluded from a custom HTTP proxy with **No proxy for**;
- assisted approvals are generally available for Copilot agent sessions; and
- enabling the sandbox through enterprise-managed settings now disables the local harness.

The cron trigger is still described as preview functionality. Treat its behavior and configuration surface as subject to change.

## Why We Are Paying Attention

A scheduled coding agent is useful for recurring work that already has a clear definition of done: update a dependency report, reproduce a known test matrix, inspect stale issues, or prepare a draft change for review. The value is not that cron is new. It is that the schedule now sits beside repository context, agent tools, MCP servers, and remote development environments inside the IDE workflow.

Those capabilities also multiply each other. A scheduled task with write access can change files. An MCP server can expose more tools or internal data. A remote session can move execution onto a different machine. A proxy exception can give that session a direct route to an internal host.

Reviewing each setting separately misses the real boundary. The effective permission of an automation is the combination of:

```text
trigger
  + repository and working-directory access
  + tool approval mode
  + MCP server capabilities
  + remote host permissions
  + network and proxy rules
  = the automation's practical authority
```

That is the unit teams should review and test.

## A Small, Useful Test

Start with a read-only maintenance task in a disposable repository or branch. A good first automation produces an artifact without publishing, merging, deploying, or contacting an external system.

For example, schedule a task that:

1. reads the repository's dependency manifests;
2. runs the existing test command;
3. writes a Markdown report under a temporary or ignored directory; and
4. stops without committing or pushing.

Use a schedule a few minutes in the future while testing. Record the local time zone shown by the UI and confirm the actual start time. Cron syntax alone does not tell you which time zone the scheduler applies, and the release note does not document that detail.

Before the run, check four controls in the plugin:

- **Permissions:** begin with **Manual Approvals**, not **Allow All**.
- **Remote access:** review **Allow creating new sessions** on every connected host, especially personal workstations.
- **MCP:** disable servers that the task does not need, then inspect every elicitation request rather than treating it as a harmless prompt.
- **Network:** review **No proxy for** entries as direct network routes, not convenience labels.

During the run, verify which machine executed the commands, which directory it used, and whether a denied command remains denied after the automation resumes. Then stop the run from its details and confirm that no child process continues in the background.

This post does not need a new example repository. The useful work is validating the plugin's actual permission and remote-execution behavior in your environment; a thin sample project would not make that boundary clearer.

## A Practical Rollout Checklist

For a team rollout, keep the first policy narrow:

### 1. Separate drafting from publishing

Let scheduled automations prepare reports, patches, or pull-request drafts. Keep merge, release, deployment, and external messaging behind a human or a separately governed CI control.

### 2. Pin the execution location

Document whether each task is expected to run locally or on a remote host. If a laptop should never accept sessions started from another client, turn off **Allow creating new sessions** there rather than relying on team memory.

### 3. Inventory MCP capabilities

An MCP server name does not describe its authority. Record whether each server can only read documentation, modify repositories, query internal systems, or perform external actions. Elicitation is an input mechanism; it is not an approval boundary by itself.

### 4. Keep network exceptions explicit

The new **No proxy for** setting can be necessary for a local MCP server or internal development host. It can also bypass inspection or routing that the custom proxy was meant to enforce. Add exact hosts, avoid broad suffixes where possible, and document why each exception exists.

### 5. Test cancellation and recovery

Stopping a run is part of the safety model. Test it while a harmless long-running command is active. Also test an IDE restart and a lost remote connection, because GitHub says shared remote sessions can persist across IDE restarts and resume when another device opens them.

### 6. Preserve evidence

Keep the automation definition, plugin version, approval mode, connected host, MCP configuration, and run result together. A generated patch without its execution context is hard to audit when several clients and machines can participate.

## Constraints To Understand Before Shipping

- **The scheduler is preview functionality.** Expect behavior and UI changes, and avoid making it the only path for a critical deadline.
- **The release note does not specify cron time-zone semantics.** Prove the schedule with a near-term test before relying on it across regions or daylight-saving changes.
- **Remote creation is enabled by default when the remote-access path is in use.** Review the host setting rather than assuming sessions can only originate from the machine in front of you.
- **A sandbox is not the same as no authority.** Repository mounts, credentials, MCP tools, network access, and remote-host permissions still determine what a session can reach.
- **Proxy bypasses change the network boundary.** An internal host excluded from the proxy is reached directly.
- **MCP elicitation can request information mid-run.** Operators need guidance on what may be entered and which requests should be declined.
- **Scheduled IDE automation is not a replacement for CI.** CI remains the better home for deterministic, reviewable build and release gates.

## Cost And Operational Notes

The update is delivered through the GitHub Copilot plugin for JetBrains IDEs. GitHub Copilot is offered through paid individual and organization plans, with current pricing and feature availability documented on GitHub's plans page. The changelog does not state a separate charge for cron-triggered automations.

The less visible cost is compute and machine availability. A task running on a developer workstation consumes that machine's CPU, memory, battery, network, and local tool access. A task running in a remote environment inherits the cost and lifecycle of that environment. Confirm which host stays online, where logs live, and who owns failed or overlapping runs.

Also set a concurrency expectation. A frequent schedule that takes longer than its interval can create overlapping work unless the product prevents it. The release note does not describe overlap handling, so test it with a harmless task before scheduling anything stateful.

## What We Would Watch Next

GitHub's next useful documentation step would be a precise contract for time zones, missed schedules, retries, overlap behavior, execution history, and retention. Those details determine whether teams can use IDE automations as dependable operations or should keep them as best-effort personal workflows.

We would also watch how enterprise policy covers remote-session creation, proxy exclusions, MCP elicitation, and scheduled triggers together. A single policy view is more valuable than four independent switches because the risk comes from their composition.

For now, use the feature for bounded drafting and inspection tasks. Prove the schedule, machine, permissions, cancellation path, and network reach before letting an unattended run modify anything that matters.

## References

- [GitHub Changelog: Automations cron trigger and more in Copilot for JetBrains](https://github.blog/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/)
- [GitHub Docs: About GitHub Copilot plans](https://docs.github.com/en/copilot/get-started/plans)
- [JetBrains Marketplace: GitHub Copilot plugin versions](https://plugins.jetbrains.com/plugin/17718-github-copilot--your-ai-pair-programmer/versions)
- [Model Context Protocol: Elicitation](https://modelcontextprotocol.io/specification/2025-06-18/client/elicitation)

