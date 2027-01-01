---
layout: post
title: "DuckDB dux: Test Local AI Against Answers You Already Know"
date: 2027-01-01 04:05:00 -0600
categories: [ai, engineering]
tags: [local-ai, devtools]
description: "DuckDB's dux preview puts local AI, SQL, and a terminal in one desktop app. Start with a tiny CSV and a known answer before trusting generated analysis."
image: "/assets/images/posts/duckdb-dux-local-ai-data-check.png"
---

DuckDB's new **dux** desktop preview puts three ways of working with data in one window: ask a local model, write SQL, or use the terminal. The useful part is the short path between an answer and the query that produced it. You can ask a question, inspect the SQL, and check the result without building an agent stack or uploading a spreadsheet to a hosted model.

DuckDB announced the preview on December 16. It is worth a look for small teams doing local CSV and Parquet analysis—but start with data where you know the answer. Local inference changes where computation happens. It does not make a generated query correct.

<!--more-->

## What Changed

The [announcement](https://duckdb.org/2026/12/16/dux-preview.html) describes a native macOS and Windows app combining DuckDB with Qwen3.5 models run through llama.cpp. Conversational answers can include tables and charts, and the SQL editor includes live results, column statistics, and execution-profile inspection.

The [current project documentation](https://github.com/duckdb/dux) describes three modes: **Ask**, **SQL**, and **Terminal**. Ask shows the SQL behind its answers. Its queries run in a read-only transaction with row and time limits; changes are presented as proposals requiring a separate **Run This** action. That is a useful review point, not a reason to skip reading the statement.

This is a preview, not a promise of identical behavior across platforms or versions. The repository explicitly says the Windows version does not yet have everything the Mac app has.

## Check The Build, Not Just The Launch Post

There is an important discrepancy in the published guidance. The announcement describes Metal acceleration on macOS, Vulkan on Windows, and an 8 GB laptop running the smallest model comfortably. The current README instead describes CPU inference for the Windows build, recommends smaller models there, and says no model is offered below 16 GB of memory.

For an installation decision, use the requirements and release notes for the build you actually download. Do not buy hardware based only on the launch article.

The README lists macOS 13 or later on Apple silicon or Intel, and Windows 11 installers for x64 and ARM64. It describes a roughly 2.7 GB download for Qwen3.5 4B and 5.7 GB for 9B. Download size is not a complete memory budget: leave room for the application, data, query execution, and other processes. The SQL editor and terminal remain useful without a model.

## A Five-Row Acceptance Test

Save this synthetic data as `orders.csv`. No customer records or cloud account are needed.

```csv
order_id,region,status,amount
1,North,paid,100
2,North,refunded,40
3,South,paid,75
4,South,paid,25
5,North,pending,60
```

Download dux from the project's [release page](https://github.com/duckdb/dux/releases), choose a model suitable for the machine, and open the CSV in Ask. Use this deliberately specific question:

> Sum amount by region for rows whose status is exactly paid. Exclude refunded and pending rows. Show the SQL and the number of included rows per region.

The expected result is **North: 100 from one row; South: 100 from two rows**. An equal total is intentional: a chart alone can hide a wrong row count.

Inspect the generated query. It should filter before aggregation and count the rows that survive that filter. For an independent SQL check, use the following in the SQL editor, replacing the filename with the actual local path if needed:

```sql
SELECT
    region,
    COUNT(*) AS paid_orders,
    SUM(amount) AS paid_amount
FROM read_csv('orders.csv', header = true)
WHERE status = 'paid'
GROUP BY region
ORDER BY region;
```

Then ask a less precise question: “What is our revenue by region?” Does the model ask what revenue means, or silently choose a definition? A successful first query does not settle that second question. Real datasets add refunds, taxes, currencies, duplicate orders, and date cutoffs; those are business rules, not just SQL syntax.

This is a proposed acceptance test, not a benchmark of dux's model accuracy. We have not run the desktop app for this note. A separate example repository would add little: the complete fixture and reference query fit here.

## Local Does Not Mean Network-Free

The README says inference and conversation data stay on the computer and the app has no telemetry or account requirement. It also documents network activity for model downloads, update checks, extension installation, and queries that name remote data sources.

For an offline trial, download the model first, use the synthetic local CSV, and check the relevant update and extension settings. Do not treat a local model as proof that every possible SQL query is offline. A query naming an HTTPS or S3 resource has a different data-access path.

Local storage also deserves attention. The project says saved sessions, kept results, and diagnostic information remain in the user's local application storage. Apply the same device access and backup rules you would use for the source files. Begin with copies rather than the only copy of an important database, and review any proposed write before approving it.

## Cost And Operational Notes

This workflow needs no paid inference API, hosted warehouse, or subscription account. Its costs are local: model storage, download bandwidth, memory, CPU or GPU time, and the time spent checking an answer.

Keep a short evaluation record: app version, model, operating system, input-file version, prompt, generated SQL, expected result, and observed result. Compare a handful of real questions with known answers before choosing a larger model. Bigger downloads are not a substitute for clear metric definitions.

For now, the most useful test is simple: can a teammate get a correct answer, explain its filter and grouping, and reproduce it in SQL? dux makes that loop easier to try. Keep the query and the known answer close together.

## References

- [DuckDB: The dux Local User Interface for DuckDB (Preview), December 16, 2026](https://duckdb.org/2026/12/16/dux-preview.html)
- [dux project documentation: requirements, modes, privacy, and network behavior](https://github.com/duckdb/dux)
- [dux releases and platform-specific notes](https://github.com/duckdb/dux/releases)
