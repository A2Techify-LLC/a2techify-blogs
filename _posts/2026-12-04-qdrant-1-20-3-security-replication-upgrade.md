---
layout: post
title: "Qdrant 1.20.3 Is a Security and Replication Upgrade, Not a Routine Patch"
date: 2026-12-04 07:30:00 -0600
categories: [security, engineering]
tags: [security, infrastructure]
description: "Qdrant 1.20.3 closes unauthenticated denial-of-service paths, restores TLS verification for snapshot URLs, and fixes several replica consistency failures."
image: "/assets/images/posts/qdrant-1-20-3-security-replication-upgrade.png"
---

Qdrant 1.20.3 looks like a patch release, but its change log contains the kind of fixes that should move it ahead of an ordinary maintenance window.

The release limits an unauthenticated gRPC health-check decompression path that could exhaust memory, prevents deeply nested REST queries from overflowing a worker stack, restores certificate verification for user-provided snapshot URLs, and hardens snapshot and quantization-data validation. It also fixes several ways a replica could become stale or lose operations during snapshot and WAL delta transfers.

There is no new application API to adopt. The practical work is to inventory exposed Qdrant nodes, take a tested snapshot, upgrade to 1.20.3 or newer, and verify both query behavior and cluster health.

<!--more-->

## What Changed

The Qdrant team groups ten items under security in the 1.20.3 release notes, and three deserve immediate operator attention.

- The public and internal gRPC health services accepted compressed messages without a decoded-size limit. Because health checks skip authentication, a small gzip payload could expand to gigabytes and cause the process to be killed for running out of memory. The fix caps decoded health-check messages at 4 KiB.
- A REST request with deeply nested prefetches, filters, or formulas could overflow the worker stack before the existing prefetch-depth check ran. The underlying deserialization path used progressively more stack as nesting increased. The replacement keeps stack growth linear.
- When Qdrant TLS was enabled without \`tls.ca_cert\`, the outgoing client used for user-provided snapshot URLs accepted any certificate and hostname. An attacker in the network path could potentially serve a forged snapshot or capture the API key sent with the request. Version 1.20.3 verifies those certificates.

The release also validates sparse indexes and product-quantization data while restoring snapshots, limits access and memory use for the \`StorageRead\` gRPC API, rejects payloads nested beyond 100 levels, honors the snapshot-URL recovery control on internal shard recovery, fixes a use-after-free read after a failed memory-map resize, and stops logging point payloads and vectors.

Qdrant's release notes do not assign CVEs or severity scores to these entries. Do not invent a score from the wording. Prioritize the upgrade from actual exposure: reachable ports, authentication and network controls, snapshot workflows, and whether the node participates in a cluster.

## Why It Matters

Security is only half of this release. Qdrant 1.20.3 also corrects several failure modes around the write-ahead log, snapshots, shard transfers, and consensus.

The fixed cases include:

- a WAL delta transfer leaving one replica with an operation other replicas never received;
- recovery skipping an update that was cancelled before its WAL write, leaving a replica silently stale;
- WAL truncation passing operations still needed by a snapshot or shard transfer;
- a cancelled shard transfer dropping the local shard until restart;
- deleted points returning after a shard snapshot transfer; and
- optimizers not starting on a restored shard until another write arrived.

These are not reasons to assume every older cluster is corrupt. They are reasons to treat the release as a data-integrity upgrade and to validate results after rollout instead of checking only that the process restarted.

For a replicated collection, record collection and cluster state before the change. After each rollout step, compare replica states, search a known canary set, and inspect logs for transfer, WAL, optimizer, or consensus errors. A green container status is necessary, not sufficient.

## A Small Upgrade Check

First, identify the version actually serving traffic. Qdrant's root endpoint returns version information:

\`\`\`bash
curl --fail --silent --show-error \
  http://127.0.0.1:6333/ | jq
\`\`\`

If API-key authentication protects the endpoint, send the key from the environment rather than writing it into a script or repository:

\`\`\`bash
curl --fail --silent --show-error \
  --header "api-key: \${QDRANT_API_KEY}" \
  http://127.0.0.1:6333/collections | jq
\`\`\`

For Docker Compose, pin an explicit release instead of relying on \`latest\`:

\`\`\`yaml
services:
  qdrant:
    image: qdrant/qdrant:v1.20.3
    volumes:
      - qdrant_storage:/qdrant/storage
\`\`\`

Then use the deployment's normal backup and rollout process:

\`\`\`bash
docker compose pull qdrant
docker compose up -d qdrant
docker compose logs --tail=200 qdrant
\`\`\`

Run the same known queries before and after the upgrade. Include at least one dense-vector query, one sparse or hybrid query if the application uses it, and one query with production filters. Confirm point counts and collection status, and prove that a newly written canary point is visible through the normal application path.

This post does not need an example repository. The useful test belongs against the reader's own collections, filters, snapshots, and topology; a toy client would hide the operational work that matters.

## Snapshot And TLS Checks

Take a fresh snapshot before upgrading, but do not count a snapshot as a backup until a restore has been tested outside the active data path.

Version 1.20.3 changes an important edge case for remote snapshot recovery. If the snapshot server uses a certificate signed by a private certificate authority, configure Qdrant with that CA. The release intentionally stops accepting an unverified certificate for a user-provided HTTPS snapshot URL merely because Qdrant TLS is enabled without \`tls.ca_cert\`.

That means an old recovery job pointed at an internal HTTPS host may begin failing after the upgrade. The right fix is to supply the trusted CA and keep hostname verification intact. Do not work around the failure by switching a protected snapshot URL to plaintext HTTP or disabling verification elsewhere.

Also review who can initiate snapshot recovery and which destinations the Qdrant host can reach. Snapshot recovery combines outbound network access, stored data, and often an API credential. Treat its URL and authorization controls as a privileged restore interface.

## Exposure And Rollout Notes

Start with nodes whose REST port \`6333\`, gRPC port \`6334\`, or internal cluster interfaces are reachable from networks that do not need them. The health-check issue is specifically notable because those endpoints are intentionally unauthenticated. An API key on normal collection operations does not compensate for broad network exposure of every service.

Before the rollout:

1. inventory versions, images, ports, and ingress rules;
2. record collection, shard, replica, and optimizer state;
3. take and restore-test a current snapshot;
4. save representative query results and point counts;
5. confirm private-CA configuration for HTTPS snapshot sources; and
6. read the release notes for behavior that touches the deployment's filters, storage, or resharding workflows.

For a cluster, use the team's documented rolling procedure and keep the rollout observable. Pause if a replica remains partial or dead, consensus repeatedly changes leaders, transfers do not settle, or query results differ from the canary baseline. Do not turn a security upgrade into an uncontrolled all-node restart.

Afterward, check that backups still complete, remote restores reject an untrusted certificate, health probes remain within the new message limit, and logs no longer expose point payloads or vectors. Retain the pre-upgrade snapshot until the upgraded system has completed a normal backup cycle and that backup has passed a restore test.

## Cost And Operational Notes

- **The software upgrade is free.** Qdrant is open source; the cost is operator time, image transfer, restart or failover capacity, and validation.
- **Sparse and filtered workloads may improve.** The release notes report sparse-vector search improvements of 1.7x to 4.9x, roughly 2x faster filters on unindexed payload fields, and faster BM25 and full-text paths. Treat those as upstream measurements, not a promise for every dataset.
- **Do not combine too many changes.** Upgrade the Qdrant version separately from schema, quantization, resharding, or storage changes so regressions have a smaller search space.
- **Watch cold storage memory.** The release fixes a high-memory regression in broad filtered searches against cold on-disk payload indexes introduced in 1.20.1.
- **Keep ports private.** Bind to controlled interfaces, use firewall or security-group rules, and terminate public access through an authenticated application boundary.
- **Test restore, not just snapshot creation.** This release's snapshot-validation fixes are another reminder that producing an archive and successfully recovering from it are different checks.

## What We'd Watch Next

We would watch for a formal security advisory or downstream distribution notice that adds affected-version ranges or severity details. The 1.20.3 release notes describe the fixes but do not provide those labels.

We would also watch replica behavior through the next snapshot transfer, resharding event, and node replacement. Several corrected bugs lived in recovery paths that a steady-state query benchmark will never exercise.

The immediate decision is simpler: if a team operates Qdrant, especially with reachable gRPC services, remote snapshot recovery, or multiple replicas, 1.20.3 should be handled as a security and data-integrity upgrade rather than left in the routine patch queue.

## References

- [Qdrant 1.20.3 release notes](https://github.com/qdrant/qdrant/releases/tag/v1.20.3)
- [Qdrant PR #11681: limit gRPC health-check message size](https://github.com/qdrant/qdrant/pull/11681)
- [Qdrant PR #11690: fix stack overflow on deeply nested REST requests](https://github.com/qdrant/qdrant/pull/11690)
- [Qdrant PR #11713: verify certificates for user-provided snapshot URLs](https://github.com/qdrant/qdrant/pull/11713)
- [Qdrant documentation: security](https://qdrant.tech/documentation/operations/security/)
- [Qdrant documentation: snapshots](https://qdrant.tech/documentation/operations/snapshots/)
- [Qdrant documentation: distributed deployment](https://qdrant.tech/documentation/operations/distributed_deployment/)
