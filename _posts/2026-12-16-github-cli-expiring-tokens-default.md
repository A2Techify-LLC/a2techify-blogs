---
layout: post
title: "GitHub CLI Expiring Tokens: What Changes in 2.108"
date: 2026-12-16 19:10:00 -0600
categories: [security, engineering]
tags: [github, security, devtools]
description: "GitHub CLI 2.108 makes short-lived, auto-refreshing OAuth credentials the default for new browser sign-ins. Here is how to migrate existing logins without breaking Git or automation."
image: "/assets/images/posts/github-cli-expiring-tokens-default.png"
---

A GitHub CLI login used to leave a credential valid until someone revoked it. That was convenient, but a copied token could remain useful to an attacker for just as long.

GitHub CLI 2.108 changes the default for new browser-based sign-ins. `gh auth login` now requests a short-lived OAuth access token plus a rotating refresh token. The CLI refreshes the access token when needed, so normal interactive work continues while a leaked access token stops working within hours.

This is a worthwhile security default, but upgrading the binary alone does not migrate an existing login. Teams need to handle that detail deliberately.

<!--more-->

## What Changed

Starting with GitHub CLI 2.108.0, a browser or device-flow login requests expiring credentials by default. GitHub first offered this as an opt-in in version 2.103.0; 2.108.0 makes it the normal path for new interactive sign-ins.

The important boundaries are:

- Existing GitHub CLI credentials do not change during an upgrade.
- Tokens supplied with `gh auth login --with-token` do not change.
- `GH_TOKEN` and `GH_ENTERPRISE_TOKEN` values do not become refreshable.
- GitHub CLI refreshes credentials it manages, not copies saved by another script or extension.
- The old `gh auth login --expiring` flag is deprecated because expiring credentials are now the default.

GitHub says the feature is available on GitHub.com, GitHub Enterprise Cloud, and GitHub Enterprise Server 3.23 or later. On an older server, the CLI falls back to a non-expiring token and reports that behavior.

## Why We Are Paying Attention

Developer credentials tend to live on machines with source code, package registries, deployment tools, and production access. Reducing the useful lifetime of a copied access token limits one common failure mode without forcing developers to authenticate every few hours.

The operational model is simple:

```text
gh command
    |
    v
short-lived access token valid? -- yes --> GitHub API
    |
    no
    v
GitHub CLI exchanges rotating refresh token
    |
    v
new short-lived access token -----------> GitHub API
```

The improvement depends on keeping GitHub CLI in the path. If a script runs `gh auth token` once, writes the result to a file, and reuses it indefinitely, that copy cannot refresh itself. It will eventually fail, which is safer than indefinite access but can surprise an unattended job.

## A Safe Migration Check

First, inspect the installed version and authentication state:

```bash
gh version
gh auth status
```

Upgrade GitHub CLI through the package manager or installation method your machine already uses. Confirm that the result is 2.108.0 or newer before changing credentials.

`gh auth status` reports whether the current token expires. It hides the token by default; do not add `--show-token` to logs, tickets, or shared terminal recordings.

To move an existing interactive login to the new credential type, GitHub recommends signing out and signing in again:

```bash
gh auth logout --hostname github.com
gh auth login --hostname github.com
gh auth status
```

Signing out revokes the current token. Before doing this on a workstation that runs local automation, inventory anything that might rely on the same stored credential. Schedule the change when a brief interruption is acceptable, then test the operations the machine actually performs:

```bash
gh api user --jq .login
gh repo view OWNER/REPOSITORY --json nameWithOwner
git ls-remote https://github.com/OWNER/REPOSITORY.git HEAD
```

Replace the placeholders with a repository the account can read. These checks confirm API access and, when relevant, Git over HTTPS without printing a credential.

This post does not need an example repository. The behavior is credential lifecycle management, and the useful test is against each operator's real GitHub host and credential-helper chain.

## Git Over HTTPS Needs The CLI In The Loop

For Git over HTTPS, configure GitHub CLI as a credential helper so it can provide and refresh the credential:

```bash
gh auth setup-git --hostname github.com
```

GitHub recommends Git 2.46 or newer. With those versions, GitHub CLI can mark a credential as expiring so another caching helper does not retain it beyond its lifetime.

Inspect the active helper configuration if HTTPS pushes start failing after migration:

```bash
git --version
git config --show-origin --get-all credential.helper
gh auth status
```

SSH-based Git operations are separate. An OAuth credential change does not rotate an SSH key, and `gh auth setup-git` is unnecessary for a repository whose remote uses `git@github.com:...`.

## Fix Scripts That Cache `gh auth token`

For a local script that intentionally uses the current interactive identity, retrieve the token immediately before the request instead of storing it for later:

```bash
gh auth token | command-that-reads-a-token-from-stdin
```

Prefer a tool's standard-input or file-descriptor support so the token does not appear in command arguments, process listings, or debug output. Never enable shell tracing around credential retrieval.

For CI and unattended automation, do not build a dependency on one person's refresh token. Continue to use the platform credential intended for that environment:

- In GitHub Actions, map the workflow's `github.token` to `GH_TOKEN` and keep permissions minimal.
- For external automation, prefer a GitHub App installation token or another purpose-built, scoped credential.
- Treat a manually supplied personal access token as a separate credential lifecycle; this CLI change does not rotate it for you.

The new default improves interactive sign-ins. It is not a general token-rotation service for every GitHub integration.

## Cost And Operational Notes

- **There is no separate fee for the credential behavior.** It is part of GitHub CLI authentication, though normal GitHub product and enterprise plan terms still apply.
- **The refresh token remains sensitive.** Short-lived access tokens reduce exposure time; they do not make the stored credential harmless. Keep the operating-system keyring and workstation protected.
- **Shared configuration is a poor fit.** GitHub documents non-expiring credentials as a possible compatibility escape hatch for configurations shared across machines or containers. A dedicated automation identity is usually easier to reason about than sharing an interactive CLI state directory.
- **Interruptions during refresh matter.** The 2.108.0 release includes protection against hung or interrupted token exchanges. Still avoid terminating `gh` while it is updating authentication state.
- **Scopes do not grow automatically.** Automatic token refresh preserves access; it does not grant new permissions. Use `gh auth refresh --scopes ...` only after reviewing why a command needs more access.
- **Fallbacks should fail visibly.** If an older GitHub Enterprise Server falls back to a non-expiring token, record that exception rather than assuming the shorter lifetime is active.

GitHub provides `gh auth login --no-expiring` and an `expiring_credentials` configuration setting for compatibility. Treat either choice as an explicit exception with an owner and review date, not a default rollback.

## What We Would Watch Next

The first check is compatibility with credential managers, Git clients, IDE extensions, and scripts that read a token once and hold it. Those consumers will expose hidden assumptions as access tokens begin expiring.

We would also watch how teams inventory old GitHub CLI sign-ins. The safer default applies only after a new login, so a fleet can look upgraded while its long-lived credentials remain unchanged.

Finally, keep this change in proportion. Short-lived access tokens narrow the window after one kind of leak. Least privilege, workstation security, secret scanning, revocation procedures, and dedicated machine identities still do the larger job.

GitHub CLI 2.108 makes the secure path easier for new interactive logins. Upgrade, reauthenticate existing users deliberately, keep the CLI in the HTTPS credential path, and remove scripts that cache a token they expect to live forever.

## References

- [GitHub Changelog: GitHub CLI expiring tokens by default for new sign-ins](https://github.blog/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/)
- [GitHub Docs: Authenticating with GitHub CLI](https://docs.github.com/en/github-cli/github-cli/authenticating-with-github-cli)
- [GitHub CLI 2.108.0 release notes](https://github.com/cli/cli/releases/tag/v2.108.0)
- [GitHub Docs: Authorizing OAuth apps with expiring access tokens](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps#expiring-access-tokens)
