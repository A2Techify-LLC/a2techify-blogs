---
layout: post
title: "GitHub Actions Log Secret Scanning Is a Detection Layer, Not a Cleanup Tool"
date: 2026-12-09 02:45:00 -0600
categories: [security, engineering]
tags: [security, github, infrastructure]
description: "GitHub can now create secret-scanning alerts from completed Actions workflow logs. Here is what it detects, what it misses, and how to respond safely."
image: "/assets/images/posts/github-actions-log-secret-scanning.png"
---

GitHub has made secret-scanning alerts for Actions workflow logs generally available. After an eligible enterprise enables the policy, GitHub checks newly completed workflow logs for supported credential patterns and opens repository alerts when a secret remains visible.

This closes an awkward gap between log masking and incident response. Masking tries to stop known values from being written visibly. Log secret scanning looks for supported credential formats that still made it into the stored log.

The important limitation is in the name: this feature detects exposures. It does not remove a credential from an existing log, revoke it, or prove that nobody used it. A real alert still starts with rotation.

<!--more-->

## What Changed

GitHub Actions already masks several classes of sensitive values before storing logs. These include secrets passed to a job, `GITHUB_TOKEN`, values registered with `::add-mask::`, and some recognizable credential formats.

The new scanning layer runs when a workflow completes. It can create a secret-scanning alert for a supported provider credential that remains visible in the log. Repository security teams can find these alerts with the `location:actions-logs` filter.

GitHub says the feature is generally available to GitHub Enterprise Cloud customers with GitHub Secret Protection or GitHub Advanced Security. An enterprise owner enables **Secret scanning for Actions workflow logs** under **Policies > Advanced Security** and applies the policy to repositories that already have secret scanning enabled. The policy is off by default.

Free secret scanning for public repositories does not include workflow-log scanning. Public repositories can still benefit from normal secret scanning, push protection, and Actions masking, but this particular log-scanning capability is part of the enterprise security products.

## Why We Are Paying Attention

CI logs are a common secondary leak path. A workflow may protect its configured secret correctly and then expose a different value through:

- a tool printing its environment or configuration;
- a verbose HTTP client showing an authorization header;
- a failed deployment command echoing a full connection string;
- shell tracing with `set -x`;
- generated output that embeds a credential; or
- a third-party action logging more than the workflow author expected.

Masking and scanning address different moments in that path. Masking is preventive and value-aware: if Actions knows a value should be hidden, it replaces matching output before the log is stored. Scanning is detective and pattern-aware: after the run finishes, it looks for recognizable provider secrets that are still present.

Keeping both layers is useful. Treating either as complete protection is not.

## A Small, Safe Test

Do not validate the feature by printing a real token. Use the settings page to confirm the enterprise policy and repository coverage, then let normal workflows complete. Check alerts with the log-location filter:

```text
location:actions-logs
```

Also review workflow source for commands that expand sensitive state. This quick search finds several patterns worth inspecting without reading any secret values:

```bash
rg -n 'set -x|printenv|env\s*$|curl .*-[vV]|echo .*secret|toJSON\(.*secrets' \
  .github/workflows
```

The matches are leads, not proof of a leak. `env` can be harmless when it is setting one variable for a command, and verbose output can be safe against a local test service. Review each match in context.

For values constructed or retrieved during a job, mask them before any later command can print them:

```bash
temporary_value="$(retrieve_value_without_logging)"
echo "::add-mask::${temporary_value}"
```

Keep shell tracing disabled around both lines. Better still, avoid moving credentials through command output when the tool supports a protected file, standard input, an identity federation flow, or a short-lived credential.

This post does not need an example repository. The feature depends on enterprise policy, repository security settings, and real workflow behavior; a toy workflow would either use a fake pattern that proves little or encourage someone to print a live credential.

## What The Scanner Does Not Cover

The GA announcement names several boundaries that matter during rollout.

- **It is prospective.** Only workflow runs that complete after the feature is enabled are scanned. Existing logs are not back-scanned.
- **It uses supported provider patterns.** Generic patterns, custom patterns, and AI-detected secrets are not included in Actions log scanning.
- **Masked values do not create alerts.** That is expected: the stored log contains the mask rather than the original credential.
- **Private and internal repositories have an alert cap.** GitHub opens up to ten alerts per secret type in each workflow, and closed alerts count toward that limit. GitHub says the cap does not apply to public repositories.
- **An alert does not sanitize the log.** Anyone who already has permission to read the run may still be able to see the exposed value until access is contained and the log is removed through the appropriate GitHub controls.

Those boundaries make this a useful detector, not a historical audit or a data-loss-prevention system. Teams with custom internal token formats still need their own checks and logging controls.

## Responding To An Actions-Log Alert

Handle the alert as a credential exposure, not as a lint warning.

1. **Revoke or rotate the credential first.** Editing the workflow or deleting a log does not invalidate a token that somebody may already have copied.
2. **Identify the principal and scope.** Determine which service, environment, repositories, and privileges the credential could access.
3. **Inspect related runs.** GitHub specifically recommends checking other runs of the same workflow for additional exposure. Look at reusable workflows and called actions too.
4. **Contain log access.** Follow the organization's incident process for deleting affected workflow runs or restricting repository access. Preserve required evidence before deletion.
5. **Review provider audit logs.** Search from the earliest possible exposure through revocation, accounting for time-zone and ingestion delays.
6. **Fix the output path.** Remove verbose flags, disable tracing, patch the action or tool, and add masking where a dynamically created value must exist in the job.
7. **Reduce recurrence impact.** Prefer short-lived, narrowly scoped credentials and OpenID Connect over stored cloud keys where the provider supports it.

Closing the GitHub alert should be the final bookkeeping step, not the remediation itself.

## Cost And Operational Notes

- **Licensing matters.** Workflow-log scanning is available to GitHub Enterprise Cloud customers using GitHub Secret Protection or GitHub Advanced Security. It is not part of free public-repository secret scanning.
- **Enablement is not retroactive.** If historical CI exposure is a concern, review retained logs and provider audit data through a separate, approved incident process.
- **Start with high-risk workflows.** Deployment, package publication, infrastructure, signing, and release workflows usually hold the broadest credentials.
- **Expect triage work.** Routing alerts to an owned security queue matters more than turning on another detector nobody watches.
- **Do not weaken masking to test scanning.** The two controls are complementary. A masked secret that never reaches the stored log is the better outcome.
- **Favor ephemeral identity.** OIDC and short credential lifetimes reduce the useful window when prevention fails, though workflow permissions and trust policies still need careful review.

## What We Would Watch Next

We would watch for broader pattern support, especially custom patterns for internal credentials, and for an enterprise API or audit view that makes policy coverage easy to verify across repositories.

We would also track alert volume during the first few weeks. Repeated alerts from one workflow often point to a logging design problem rather than a series of unrelated mistakes. Fixing the shared action, reusable workflow, or CLI invocation can remove an entire class of exposures.

The practical decision is straightforward: eligible enterprises should enable the policy, verify which repositories are covered, and connect alerts to an incident workflow. But they should keep the control in its proper place. It is a valuable last detector after masking—not permission to let credentials flow through logs.

## References

- [GitHub Changelog: Secret scanning alerts for GitHub Actions workflow logs](https://github.blog/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/)
- [GitHub Docs: Secrets detected in GitHub Actions workflow logs](https://docs.github.com/enterprise-cloud@latest/code-security/concepts/secret-security/secret-scanning#secrets-detected-in-github-actions-workflow-logs)
- [GitHub Docs: Supported secret-scanning patterns](https://docs.github.com/code-security/reference/secret-security/supported-secret-scanning-patterns)
- [GitHub Docs: Using secrets in GitHub Actions](https://docs.github.com/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
- [GitHub Docs: OpenID Connect security hardening](https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect)
