---
layout: post
title: "GitHub Apps Can Drop Private Keys in Actions"
date: 2026-12-19 06:24:00 -0600
categories: [security, engineering]
tags: [github, security, ci]
description: "GitHub Apps can now trust selected Actions workflows through OIDC instead of storing an app private key. Here is the migration path and the security boundary teams still need to protect."
image: "/assets/images/posts/github-apps-actions-workload-federation.png"
---

A GitHub Actions workflow that needs access across repositories often authenticates through a GitHub App. Until now, that usually meant storing the app's private key as an Actions secret, then protecting and rotating a long-lived credential that every matching workflow run could read.

GitHub has introduced workload federation for GitHub Apps in public preview. A trusted workflow can present its GitHub-issued OpenID Connect token, exchange it for a short-lived installation token, and avoid keeping the app private key in Actions at all.

This removes a valuable secret. It does not remove the need to secure the workflow that is allowed to mint the token.

<!--more-->

## What Changed

An organization owner or GitHub App manager can now add a workload federation policy to a private, organization-owned GitHub App. The policy matches claims in the OIDC token issued to an Actions run, including:

- repository;
- top-level workflow file;
- branch;
- allowed event types; and
- optional claims such as the deployment environment or reusable workflow reference.

When every condition in one policy matches, the workflow can authenticate as the app and normally request an installation access token. GitHub's `actions/create-github-app-token` action supports this flow in version 3.5.0 and later.

The old path signs a JSON Web Token with a private key stored in a secret. The new path relies on the identity of the running workflow:

```text
trusted Actions run
        |
        v
GitHub-issued OIDC token
        |
        v
app workload federation policy -- mismatch --> denied
        |
      match
        v
short-lived app installation token
```

The installation token still carries the GitHub App installation's repository access and permissions. Federation changes how the workflow authenticates; it does not make an over-permissioned app least-privileged.

## Why We Are Paying Attention

Private keys are awkward CI credentials. They are long-lived, copied into secret stores, and often shared by several workflows. Rotation requires coordinating the app, the secret, and every consumer. A stolen key can also be used away from the original workflow until it is revoked.

OIDC ties authentication to claims about a particular run and exchanges that identity for a short-lived token. The app policy can require an exact repository, workflow file, branch, and event. Teams get fewer stored secrets and a narrower place to express trust.

The tradeoff is important: the trusted workflow becomes part of the credential boundary. Anyone who can change that workflow—or code it executes—may be able to act with the app's permissions. Branch rules, dependency pinning, trigger selection, and review are now credential controls, not optional CI housekeeping.

## A Small Migration

First, create a workload federation policy in the app's **Credentials** settings. The current preview requires all of the following:

- The app is owned by an organization.
- The app is private and installable only on that account.
- GitHub Actions is the token issuer.
- One policy names one repository, one top-level workflow file, and one branch.
- The policy allows only the events the workflow actually needs.

GitHub currently permits up to 10 policies per app. A reusable workflow does not let callers share one policy: the `workflow_ref` claim identifies the top-level caller, so each caller needs its own policy. An optional `job_workflow_ref` condition can additionally require a particular reusable workflow.

Then update the job. Store the app's client ID as a repository or organization variable rather than a secret. Remove the private-key input and grant the job permission to request an OIDC token:

```yaml
jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - name: Create a scoped GitHub App token
        id: app-token
        uses: actions/create-github-app-token@acaece7d8da19e4b5d04e168913c70a76932682e # v3.5.0
        with:
          client-id: ${{ vars.APP_CLIENT_ID }}
          permission-contents: read

      - name: Read another installed repository
        env:
          GH_TOKEN: ${{ steps.app-token.outputs.token }}
        run: gh api repos/OWNER/REPOSITORY --jq .full_name
```

Replace the owner and repository, and request only the app permissions the job uses. The full commit pin keeps the action implementation fixed even if a version tag moves.

One subtle point matters here: the job-level `permissions` block limits `GITHUB_TOKEN`. It does **not** limit the installation token. Inputs such as `permission-contents: read`, the app's registered permissions, and its installation scope control that token.

This post does not need an example repository. The useful work is configuring the policy against a team's real app and testing its actual cross-repository operation; a synthetic repository would mostly duplicate the official workflow snippet.

## Test Before Removing The Key

Run the migrated workflow through its intended event and confirm the smallest real operation succeeds. Then test the policy boundary deliberately:

1. Run it from the trusted branch and expected event; authentication should succeed.
2. Run a safe copy from a different branch; the OIDC exchange should fail.
3. Confirm the requested installation token cannot access repositories or permissions outside the app installation.
4. Review the trusted workflow's branch rules and who can approve changes.
5. Pin third-party actions to full commit hashes and avoid executing untrusted pull-request code.

A `401 Federated credential authentication failed` usually means the run's OIDC claims do not match a policy. If the job cannot obtain an OIDC token, confirm `id-token: write`. If the token action still asks for a private key, check that it receives `client-id`, not `app-id`, and that it is version 3.5.0 or later.

Keep the private-key path only until every dependent workflow has migrated and passed its checks. Then remove the Actions secret. If no other service uses that key, discard its private material as well.

## Constraints To Understand Before Shipping

- **This is a public preview.** The interface and limits can change. Pilot it with a low-risk workflow before treating it as an organization-wide standard.
- **The preview is narrow.** It supports private, organization-owned apps and GitHub Actions as the issuer. Public apps and external identity providers are not covered today.
- **Policies are limited.** Each app supports at most 10, and each policy covers one top-level workflow, repository, and branch. A large workflow fleet may need several narrowly scoped apps rather than one universal app.
- **Not every app JWT operation is federated.** GitHub documents a limited set of supported REST endpoints during the preview. Creating an installation token is the common path; unsupported app-authenticated endpoints still need a private-key-signed JWT.
- **Event restrictions matter.** Trusting a branch does not by itself exclude triggers such as `pull_request_target`, `issue_comment`, or `workflow_run`. Select only the events the workflow needs.
- **Workflow code is credential code.** Protect the branch, require review, block force pushes, prevent script injection, and do not run untrusted code before the app token is no longer available.
- **Sensitive apps deserve an environment gate.** Add an `environment` claim to the policy and use required reviewers when a human approval should precede token issuance.

## Cost And Operational Notes

GitHub does not describe a separate workload-federation charge. Normal GitHub plan, Actions usage, and app limits still apply.

The operational savings come from removing private-key distribution and rotation from Actions. Teams still need an inventory of which workflows trust each app, an owner for policy changes, and logs or alerts around sensitive app activity.

Do not turn one broad app into a federation shortcut for unrelated jobs. Every trusted workflow can request some or all permissions available to the installation unless the workflow narrows the token request. Separate apps are easier to reason about when jobs need different repositories or permission sets.

## What We Would Watch Next

The first question is whether GitHub expands beyond the current 10-policy limit and one-workflow-per-policy model. Those limits encourage tight trust boundaries, but they can become awkward for organizations with many repositories using the same controlled automation.

We would also watch support for public apps, additional issuers, and more app-authenticated REST endpoints. Those changes would determine whether teams can remove app private keys from external CI systems and services, not just GitHub Actions.

For the current preview, the practical move is smaller: choose one private app and one low-risk workflow, protect that workflow like a credential, exchange OIDC for a narrowly scoped installation token, and remove the private key only after the new path is proven.

## References

- [GitHub Changelog: GitHub Apps now trust Actions workflows as credentials](https://github.blog/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)
- [GitHub Docs: Creating a workload federation policy for a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app)
- [GitHub Docs: Configuring workload federation for GitHub Apps](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps)
- [`actions/create-github-app-token` 3.5.0 release](https://github.com/actions/create-github-app-token/releases/tag/v3.5.0)
