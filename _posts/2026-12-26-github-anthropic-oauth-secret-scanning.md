---
layout: post
title: "GitHub Secret Scanning Now Covers Anthropic OAuth Credentials"
date: 2026-12-26 07:30:00 -0600
categories: [security, engineering]
tags: [github, security, devtools]
description: "GitHub can now detect Anthropic OAuth access tokens, refresh tokens, and client secrets—and block them before a push when push protection is enabled. Here is the practical cleanup and prevention checklist."
image: "/assets/images/posts/github-anthropic-oauth-secret-scanning.png"
---

GitHub secret scanning can now detect Anthropic OAuth access tokens, refresh tokens, and client secrets. When push protection is enabled, GitHub also blocks those credentials by default before a commit reaches the repository.

This is a small changelog entry with a useful operational consequence. Teams that use Claude-connected tools, coding agents, or internal OAuth integrations should check both old repositories and current push-protection settings. Detection of a new pattern is helpful, but it does not make an exposed credential safe, and it does not mean every private repository is protected automatically.

<!--more-->

## What Changed

GitHub added six provider-specific detector types on December 26:

- Anthropic OAuth access tokens;
- Anthropic OAuth client secrets;
- Anthropic OAuth refresh tokens;
- Baseten API keys;
- LogicMonitor SCIM tokens; and
- Stone Pagamentos Transactional PRD API keys.

The three Anthropic OAuth patterns are also included in push protection by default **when push protection is enabled**. That qualification matters. GitHub says push protection for users is enabled by default for pushes to public repositories, while repository-level push protection requires GitHub Secret Protection and is disabled by default unless an administrator or security configuration enables it.

Baseten gets a different additional control: if GitHub finds a Baseten API key in a public repository, it reports the key to Baseten through the secret scanning partner program so the provider can revoke or rotate it.

GitHub describes the Anthropic patterns as user-alert and push-protection patterns, not partner-notification patterns. Do not assume Anthropic was notified or a detected OAuth credential was revoked automatically. The owner still needs to investigate and rotate it.

## Why OAuth Credentials Deserve Their Own Review

Teams often search for API keys and overlook the rest of an OAuth credential set. That leaves three different risks:

- an **access token** may authorize immediate API access until it expires or is revoked;
- a **refresh token** may be exchanged for new access tokens and can outlive the token visible in an application session; and
- a **client secret** authenticates the OAuth client and can affect every installation or user flow tied to that client.

The exact authority and lifetime depend on the OAuth application, scopes, and provider policy. The safe response is therefore not “remove the line and recommit.” Treat the credential as compromised, identify what it could access, revoke or rotate it at the issuer, and then clean up the repository as needed.

This matters more as coding agents gain repository access. A local tool can write a debug dump, copy an authentication response into a fixture, or preserve a token in a transcript without anyone intentionally creating a secrets file. GitHub scans more than the current branch: its documentation says secret scanning covers the full Git history on all branches and also scans issues, pull requests, discussions, wikis, and secret gists.

## A Small, Useful Audit

Do not paste a live or realistic-looking credential into a test repository to see whether the detector fires. Use the security controls and existing alerts instead.

### 1. Confirm coverage

For each repository that contains agent tooling or Anthropic integrations, open **Settings → Security & analysis** (the exact label can vary by plan and organization policy) and verify:

- secret scanning is active;
- push protection is active;
- the repository inherits the intended organization security configuration; and
- generic and custom patterns are enabled if the team relies on them.

For a public repository, secret scanning is available automatically for free. For organization-owned private and internal repositories, GitHub documents secret scanning as part of GitHub Secret Protection on GitHub Team or Enterprise Cloud.

### 2. Review new and historical alerts

Open **Security → Secret scanning** and filter unresolved alerts by provider or secret type. GitHub says it periodically rescans repositories when new secret types are added, so a newly supported detector can surface an older committed credential.

The new Anthropic secret-type identifiers are:

```text
anthropic_oauth_access_token
anthropic_oauth_client_secret
anthropic_oauth_refresh_token
```

If an organization exports alerts through the REST API or a security data pipeline, add these identifiers to dashboards and routing rules. Otherwise, the detector may work while the alert lands in an unowned queue.

### 3. Review bypasses

Repository push protection can be bypassed unless the organization has tightened that path. GitHub records bypasses in secret scanning alerts and the audit log. Review recent bypass reasons, especially **I'll fix it later**, which leaves an open alert.

If bypasses are too broad, use delegated bypass so selected reviewers approve requests instead of allowing every writer to make the final call alone. Test that workflow with an approved non-secret fixture or an organization-owned custom test pattern—not with a production credential.

### 4. Trace other storage surfaces

A repository alert is only one clue. Search the surrounding workflow for copies in:

- CI logs and uploaded artifacts;
- issue or pull-request comments;
- local `.env` files and shell history;
- agent transcripts and tool-call logs;
- container layers and build caches; and
- team chat or incident tickets.

Rotating the credential closes the immediate access path. Removing secondary copies reduces the chance that the old value is mistaken for a valid one later and helps prevent the replacement credential from being handled the same way.

## What To Do When GitHub Finds One

Use this order:

1. **Revoke or rotate at the issuer.** Do not wait for history cleanup.
2. **Identify scope and use.** Record the OAuth client, affected user or installation, scopes, repositories, and last known use.
3. **Review access logs where available.** Look for use outside the expected host, time, or workflow.
4. **Replace the secret through the approved secret store.** Avoid moving it into another tracked file or a long-lived CI variable without ownership and rotation metadata.
5. **Remove the committed value.** Delete it from the current code and decide whether history rewriting is justified.
6. **Close the alert with the accurate resolution.** Preserve enough incident context to explain what was rotated and why.
7. **Fix the path that leaked it.** Update ignore rules, logging, fixtures, agent permissions, or CI handling so the replacement does not follow the same route.

GitHub explicitly recommends rotating a detected credential immediately. Rewriting Git history can be disruptive and is not a substitute for revocation because clones, forks, caches, and logs may retain the old value.

## Constraints To Understand Before Relying On It

- **Detection is pattern-specific.** A supported pattern does not cover arbitrary session data, encrypted blobs, split strings, screenshots, or secrets transformed into an unrecognized format.
- **Plan and repository settings matter.** Public-repository scanning is free, but private and internal organization repositories require GitHub Secret Protection for this coverage.
- **Push protection is not universal enablement.** The new Anthropic patterns are blocked by default only inside an enabled push-protection boundary.
- **A bypass is still a path to exposure.** Monitor bypass alerts and audit events; consider delegated review for sensitive repositories.
- **Provider notification differs by pattern.** GitHub calls out Baseten partner notification in this release, but not automatic provider notification for the new Anthropic OAuth patterns.
- **A clean push does not prove a clean system.** Tokens can leak through logs, artifacts, prompts, chat, local files, or external storage that GitHub never scans.

## Cost And Operational Notes

GitHub says these detector updates are free for public repositories. Organization-owned private and internal repositories need GitHub Secret Protection, so teams should confirm licensing and coverage rather than assuming a public-repository feature applies everywhere.

The operational cost is mostly response ownership. Decide who receives new secret alerts, who can rotate an OAuth client secret, who reviews push-protection bypasses, and how quickly each credential class must be handled. A detector without a staffed route is delayed notification, not prevention.

No example repository is needed for this update. A sample containing fake token-shaped values would encourage unsafe testing and would not prove that a team’s real repositories, organization policy, alert routing, or rotation procedure work correctly.

## What We Would Watch Next

The most useful next step would be validity checking for Anthropic OAuth credentials, provided it can be done without creating new exposure. GitHub’s supported-pattern table distinguishes detection, push protection, partner notification, and validity checks; teams should not collapse those into one “covered” status.

We would also watch for organization-level reporting that makes newly added detector types easy to audit across private repositories. New patterns can reveal old leaks. Security teams need a clear way to distinguish a fresh push, a historical rescan, a bypass, and a credential that has already been revoked.

For now, verify enablement, review historical alerts, add the new identifiers to alert routing, and test the bypass process. The update is valuable because it closes a common gap around OAuth credentials—but only if someone owns what happens after detection.

## References

- [GitHub Changelog: Secret scanning adds Anthropic and Baseten detectors](https://github.blog/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/)
- [GitHub Docs: Secret scanning](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning)
- [GitHub Docs: Supported secret scanning patterns](https://docs.github.com/en/code-security/reference/secret-security/supported-secret-scanning-patterns)
- [GitHub Docs: Push protection](https://docs.github.com/en/code-security/concepts/secret-security/push-protection)

