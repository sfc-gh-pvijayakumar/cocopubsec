# AI Over Governed Clinical Data
## Healthcare: From Patient Records to Live Risk Intelligence

**Time:** 25 minutes | **Demo style:** Presenter-led
**Tool:** Cortex Code in Snowsight — conversational AI directly on your governed data
**Data:** `SG_DEMO.HEALTH` — 10 patients, 6 clinical notes, 20 lab results

---

## The Setup

> "Every hospital in Singapore runs the same morning ritual. Ward doctors review 15-20 patient charts before 8am. Each chart is 400 words of dense medical text — history, examination, investigation results, treatment plan, all in one block. Lab results come back flagged H or L with no context. Discharge summaries get written from scratch, 20-30 minutes each. I'm going to show you what happens when you just... ask for what you need."

---

## Prompt 1: Orient the Audience

**Say this:** *"Let me just ask what's here."*

**Type into Cortex Code:**
```
What patients do we have in SG_DEMO.HEALTH? Show me each 
patient's name, hospital, and the first 150 characters of 
their clinical note so I can see what we're working with.
```

**Point out:**
- Cortex Code figured out the schema, wrote the SQL, ran it — you typed zero SQL
- The notes preview cuts off — "The full notes are 3-4 times longer. This is what a ward doctor reads for every patient, every morning."
- Note the mix of hospitals: Changi General, SGH, NUH, Tan Tock Seng — "the restructured hospital network, all in one place"

---

## Prompt 2: AI Ward Handover Summaries

**Say this:** *"15-20 of these notes before morning rounds. Let's fix that."*

**Type into Cortex Code:**
```
Summarise every patient's clinical note in SG_DEMO.HEALTH.CLINICAL_NOTES 
into exactly 3 sentences for a morning ward handover:
  - What brought them in and their key diagnoses
  - The most significant finding from today's review
  - The immediate action plan and next steps

Show patient name, department, and summary as a clean table. 
Be specific — include values, drug names, and referrals.
```

**Point out:**
- Runs across all 6 patients in one go
- Read out **Tan Wei Ming's** summary aloud — the AI correctly pulls out the HbA1c of 9.2%, the CKD progression, the new Ozempic prescription, and the nephrology referral from a 400-word note
- Read out **Rajesh's** — it captures the decompensated heart failure admission, the LVEF dropping to 25%, and the daily weight monitoring instruction
- "Morning handover prep just went from 45 minutes of reading to a 60-second scan. The original note is still there for clinical accuracy — you're adding a layer, not replacing anything."

---

## Prompt 3: Build a Patient Risk Dashboard

**Say this:** *"Now let's make this something a ward manager would actually open every morning."*

**Type into Cortex Code:**
```
Build a Streamlit app that shows a patient risk dashboard for 
SG_DEMO.HEALTH. For each patient display:

- Name, hospital, and department as a header
- A one-line AI clinical summary
- Their abnormal lab results as coloured badges — 
  red for results flagged H (high), blue for L (low), 
  grey for normal results
- Current medications listed underneath

Use a two-column card layout, one card per patient. 
Give it a clean clinical look — white cards, subtle borders.
```

**What to do:** Run the app in Snowsight. Let it render. Walk around the room for a moment while it loads — give the reveal a beat.

**Point out:**
- "This is a working application. Built from a description typed in plain English."
- Hover over Rajesh's card — red badges for NT-proBNP 8,450, Troponin 45, Sodium 131 — "every critical value, immediately visible, no chart-digging required"
- Hover over Tan Wei Ming — eGFR 32 in red, ACR 285 in red — "two values that together mean his kidneys are deteriorating faster than expected. The AI flagged it. The badge is red."
- "A ward manager opens this at 7:50am. They see Rajesh and Tan Wei Ming are red before they've read a single word. They know exactly where to start."

**For Health Promotion Board attendees:**
> "HPB's use case is population health — swap patient cards for community health segments and the same capability applies. Red doesn't mean a lab flag, it means a cohort at risk."


---

## Prompt 4: Build and Deploy a Snowflake Intelligence Agent

**Say this:** *"Dashboards are great for ward managers. But what if any clinician could just ask a question — in plain English — and get an answer from both the structured data and the clinical notes? Let's build that."*

**Type into Cortex Code:**
```
Build a Snowflake Intelligence agent for clinical data in SG_DEMO.HEALTH. 
It needs two capabilities:

1. A semantic view on the structured tables (PATIENTS, LAB_RESULTS, 
   MEDICATIONS) so clinicians can ask questions like "which patients 
   have HbA1c above 9?" or "what medications is Rajesh on?"

2. A Cortex Search service on CLINICAL_NOTES.CLINICAL_NOTE so clinicians 
   can ask unstructured questions like "which patients have kidney 
   problems?" or "who was referred to nephrology?"

Then create a Cortex Agent that combines both tools with these instructions:
- You are a clinical decision support assistant for Singapore public hospitals
- Use the structured data tool for questions about lab values, medications, 
  demographics, and specific measurements
- Use the search tool for questions about diagnoses, symptoms, referrals, 
  treatment plans, and clinical context
- Always cite the patient name and source when answering
- Never provide treatment recommendations — only surface existing data

Deploy the agent to Snowflake Intelligence so clinicians can access it from the chat interface.
```

**What to do:** Let Cortex Code create the semantic view, the Cortex Search service, and the agent. Once deployed, switch to the Snowflake Intelligence UI and demonstrate it live.

**Test questions to ask the agent in Snowflake Intelligence:**
- "Which patients have abnormal kidney function?"
- "What medications is Tan Wei Ming currently on and why?"
- "Show me all patients with HbA1c above 8%"
- "Who has been referred for urgent specialist review?"

**Point out:**
- The agent chose the right tool for each question — structured query for lab values, search for clinical context
- It cites the source: the patient name, the note, the specific value
- "This is the same governed data. Same role-based access. Same audit trail. But now any authorised clinician can query it conversationally — no SQL, no dashboard navigation, no waiting for a data team."
- "The semantic view defines what 'abnormal kidney function' means in terms of actual eGFR thresholds and ACR values. The search service finds mentions of kidney problems in free text. The agent decides which tool to use based on the question."

**For the audience:**
> "This is the full picture. Structured data plus unstructured clinical notes, unified through one conversational interface, governed by Snowflake's security model. A clinician logs in, asks a question, gets a trustworthy answer with citations. That's Snowflake Intelligence."

---

## The Close

> "Four prompts. Plain English. We went from raw clinical notes to a working ward dashboard to a conversational AI agent that any clinician can use. No SQL. No data engineering project. No separate AI tool — this runs inside Snowflake, where the data already lives, with the governance and audit trail that healthcare data requires."

---

*Next: [Exercise 3 — Public Sector Document Intelligence](exercise-3-public-sector-document-intelligence.md)*
