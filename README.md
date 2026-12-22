# 🏢 Commercial Real Estate Broker Directory Extraction

Aggregates broker/agent contact and specialization data from the public directories of major
commercial real estate firms — CBRE, Colliers, Cushman & Wakefield, Avison Young, Newmark,
Savills, Marcus & Millichap, Transwestern, and others — into one combined lead dataset.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Scrapy](https://img.shields.io/badge/Scrapy-60A839?style=flat-square&logo=scrapy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Sources](https://img.shields.io/badge/Sources-10%2B%20CRE%20firms-blue?style=flat-square)
![Status](https://img.shields.io/badge/Source-Private-lightgrey?style=flat-square)

> 📝 This repo is a write-up of a project I built. The production source is kept private —
> happy to walk through the code or share a sample output on request.

## Contents

- [What it does](#what-it-does)
- [Architecture](#architecture)
- [How it works](#how-it-works)
- [Why it was hard](#why-it-was-hard)
- [Result](#result)

## What it does

- Crawls each firm's public broker/agent directory (name, office location, specialization —
  e.g. "Office, Industrial & Logistics", "Retail", "Multifamily") across dozens of city offices.
- Normalizes every firm's different directory layout into one consistent lead schema.
- Combines results from all sources into a single deduplicated dataset usable for outreach or
  market-coverage analysis.

## Architecture

```mermaid
flowchart TB
    CBRE["CBRE"] --> X["URL-discovery pass\n(for JS-heavy sources)"]
    COL["Colliers"] --> X
    CW["Cushman & Wakefield"] --> X
    OTH["...other CRE firms"] --> SP
    X --> SP["Per-firm Scrapy spiders"]
    SP --> NORM["Normalize to\ncommon schema"]
    NORM --> DEDUP["Dedup & merge"]
    DEDUP --> OUT[("Combined\nlead dataset")]
```

## How it works

<details>
<summary><strong>One spider per firm</strong></summary>

<br>

Each brokerage's directory has its own HTML structure, pagination scheme, and location
filtering — there's no shared "real estate directory" template, so each source gets its own
small, focused spider rather than one brittle generic one.
</details>

<details>
<summary><strong>URL-discovery pass before extraction</strong></summary>

<br>

For the firms with heavier, JS-driven listing pages, a separate pass first collects every
individual profile URL, which the extraction spider then works through — splitting "find
everything" from "extract one record" keeps each step simple and restartable on its own.
</details>

<details>
<summary><strong>Common output schema</strong></summary>

<br>

Regardless of source, every record lands in the same `profile_link / location / specialization`
shape, so downstream merging and dedup logic only has to be written once.
</details>

## Why it was hard

- Ten-plus different site structures, several using heavier JS rendering that plain HTTP
  requests couldn't handle, meaning the right tool (lightweight HTTP vs. browser automation) had
  to be picked per source rather than applying one approach everywhere.
- Keeping the per-firm spiders independent enough that one site changing its layout doesn't
  break the whole pipeline, while still merging cleanly into one combined dataset at the end.

## Result

A single, deduplicated broker contact dataset spanning multiple major CRE firms and dozens of
city offices, built from sources that share no common structure.
