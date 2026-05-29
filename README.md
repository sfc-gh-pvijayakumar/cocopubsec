# Cortex Code Demo Kit
## Singapore Healthcare & Public Sector AI
### Prepared for Accenture Singapore — May 2026

---

## What Is This Kit?

This is a **ready-to-run AI demo kit** for Snowflake Cortex AI. It is designed to be delivered as a **presenter-led demonstration** — the presenter runs all queries live in Snowsight while participants observe.

**After today's session, take this kit with you.** Run it for your own clients. Everything is self-contained — no external data, no configuration, no dependencies outside Snowflake.

---

## What You'll Demo

| # | Demo | Value | Time |
|---|------|-------|------|
| Setup | Demo environment setup | Governed data loaded, ready to query | 10 min |
| Demo 1 | AI Over Governed Clinical Data | Patient records → risk dashboard, AI summaries, talk to your data | 25 min |
| Demo 2 | AI Over Governed Case Data | Citizen submissions → triage dashboard, structured briefs, draft responses | 20 min |
| Wrap | Q&A | | 5 min |

---

## Prerequisites

- Snowflake account with Cortex AI enabled (AWS ap-southeast-1 or any supported region)
- Warehouse at MEDIUM size or larger
- `CREATE DATABASE` privilege (SYSADMIN or ACCOUNTADMIN role)
- Cortex Code open in a Snowsight worksheet

---

## Running the Demo

### Step 1 — Set up the demo data (run once)
Open `exercises/exercise-1-getting-started.md` and run the SQL blocks in order. This creates the `SG_DEMO` database with all tables and data. Takes about 2 minutes.

### Step 2 — Run Demo 1: Healthcare
Open `exercises/exercise-2-healthcare-ai-analytics.md`. Each task has a SQL block to copy-paste into a Snowsight worksheet. Run in sequence and walk the audience through the AI outputs.

### Step 3 — Run Demo 2: Public Sector
Open `exercises/exercise-3-public-sector-document-intelligence.md`. Same pattern.

### To reset and run again
Re-run Exercise 1 — it uses `CREATE OR REPLACE`, so it resets everything cleanly in about 2 minutes.

---

## Customising for Your Client

| To customise... | How |
|---|---|
| Agency / hospital names | Update `REGISTERED_AT` and `AGENCY` values in Exercise 1 SQL |
| Add more cases | Append rows to the INSERT statements in Exercise 1 |
| Change the AI model | Replace `'llama3.1-70b'` with `'mistral-large2'` or `'claude-3-5-sonnet'` |
| Deeper on one use case | Add more SQL tasks to Exercise 2 or 3 |
| Different vertical | Re-use the Exercise 1 pattern to generate new domain data |

---

## File Structure

```
cortex-code-enablement-accenture-SG/
├── README.md                                                 ← You are here
├── presenter-guide.md                                        ← Talking points, timing, Q&A
├── presenter-guide.html                                      ← Web version of presenter guide
├── exercises/
│   ├── exercise-1-getting-started.md                        ← Data setup (run once)
│   ├── exercise-2-healthcare-ai-analytics.md                ← Healthcare AI demo
│   └── exercise-3-public-sector-document-intelligence.md   ← Public sector AI demo


```

---

## The Demo Data

This kit uses **fictional** Singapore-themed data that mirrors real agency scenarios:

| Demo | Fictional Context | Real-world Parallels |
|------|-------------------|----------------------|
| Healthcare | SingCare Health Network — restructured hospital + polyclinic data | SingHealth, NUHS, NHG, MOH |
| Public Sector | OneGov Services — multi-agency case management platform | ICA, MSF, IRAS, LTA, PUB, MHA |

Data is deliberately long, complex, and unstructured — so the AI transformation is immediately obvious to any audience.

---

## The Key Message

> **"Your staff spend hours reading, summarising, and routing documents. Snowflake Cortex AI does this in seconds — governed, auditable, without moving data outside Snowflake."**

---

## After This Session

- Share the zip file with colleagues — anyone can run this kit
- HTML versions in `html/` open in any browser without Cortex Code
- To present slides: open `Cortex_Code_Enablement_Accenture_SG.pptx`
