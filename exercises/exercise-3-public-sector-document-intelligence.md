# AI Over Governed Case Data
## Public Sector: From Citizen Submissions to Live Triage Intelligence

**Time:** 20 minutes | **Demo style:** Presenter-led
**Tool:** Cortex Code in Snowsight — conversational AI directly on your governed data
**Data:** `SG_DEMO.PUBLIC_SECTOR` — 6 citizen cases across MSF, ICA, IRAS, LTA, PUB

---

## The Setup

> "Same tool. Different domain. I haven't changed anything — same database, same Cortex Code session. What we showed you in healthcare works identically here."

> "Every agency in this room handles citizen submissions — ComCare applications, work pass appeals, tax disputes, traffic incidents, infrastructure emergencies. The citizen describes their situation in a paragraph. The case officer reads it, manually extracts the key fields, decides which team gets it, and writes an acknowledgement. Watch what happens when you just describe what you want instead."

---

## Prompt 1: Show the Inbox

**Say this:** *"Let me pull up the case inbox."*

**Type into Cortex Code:**
```
Show me the citizen cases in SG_DEMO.PUBLIC_SECTOR.CITIZEN_CASES — 
agency, case type, applicant name, priority, status, and the first 
300 characters of each case description.
```

**Point out:**
- Cases across MSF, ICA, IRAS, LTA, PUB — "every agency in this room"
- One CRITICAL (PUB), one URGENT (MSF) — "but right now those are manually assigned fields, someone read the whole thing and typed that in"
- The description cuts off — "the full submissions are 3 to 5 times longer"

**Then show one in full:**
```
Show me the complete case description for the MSF case 
submitted by Hamidah binte Othman.
```

> "400 words. Single mother, three children, one with autism, just retrenched, three months of rental arrears, unpaid maintenance, food insecurity — all of this buried in narrative prose. A case officer reads this, manually types: applicant name, NRIC, what's requested, urgency level. Then writes an acknowledgement. Multiply this by 50 a day."

---

## Prompt 2: Structure the Unstructured

**Say this:** *"Let's extract what matters."*

**Type into Cortex Code:**
```
Each case description in SG_DEMO.PUBLIC_SECTOR.CITIZEN_CASES is a wall 
of unstructured text. For every case pull out:

  - Applicant name and NRIC or UEN
  - Primary request in one sentence
  - Secondary requests as a list
  - The 3 most important facts from the submission
  - Urgency: CRITICAL, HIGH, MEDIUM, or LOW

Show as a clean table, one row per case.
```

**Point out:**
- For **Hamidah (MSF)**: primary request correctly identified as emergency financial assistance, secondary requests (food bank, legal aid, educational costs) correctly listed, urgency HIGH — "not a keyword match, the AI read the whole thing and understood the situation"
- For **TechAxis / ICA (EP appeal)**: UEN extracted, EP reference number extracted, rejection reason and counter-arguments both captured — "all from one paragraph"
- For **Ng Beng Huat (IRAS)**: the AI identifies this specifically as a tax exemption claim and flags the legislation cited (Section 13(1)(l)) and the employer IR8A error as the root cause — "that requires understanding tax law context, not just pattern matching"

> "For any agency in this room — this is your intake process. AI reads it, structures it, and hands a brief to the case officer. They start from structured information, not from page 1 of a 400-word narrative."

---

## Prompt 3: Build a Live Triage Dashboard

**Say this:** *"Now let's build something the team lead actually opens on Monday morning."*

**Type into Cortex Code:**
```
Build a Streamlit app that's a case triage dashboard for 
SG_DEMO.PUBLIC_SECTOR.CITIZEN_CASES.

At the top: a donut chart showing the breakdown of cases 
by urgency (CRITICAL, HIGH, MEDIUM, LOW) — derive the urgency 
from each case description using Cortex AI.

Below: a colour-coded case table showing each case as a row with:
  - Case reference and agency
  - Applicant name  
  - AI-determined urgency with colour coding 
    (red = CRITICAL, orange = HIGH, yellow = MEDIUM, green = LOW)
  - Primary request in one sentence
  - Recommended first action

Make it look like something a real case management supervisor 
would use to start their morning.
```

**What to do:** Let it build. Let it render. Give it a moment.

**Point out:**
- "A working case management interface. From one paragraph of instructions."
- The donut chart shows the urgency split at a glance — "before a supervisor has read a single submission, they can see there's one CRITICAL case that needs immediate action"
- Red row: the PUB water emergency — "a dialysis patient, stranded elderly residents, flooding — the AI read that and flagged CRITICAL immediately"
- Red row: the MSF elder abuse case — "bruising, financial exploitation, elderly person with no family support — the AI recommended SPF, AIC, and legal aid involvement without being told which agencies handle elder abuse"
- "Compare this to a case officer starting their Monday morning with an inbox of 50 unread submissions. One view, every case classified, the urgent ones at the top."

**For MSF attendees (Pinetree project):**
> "The elder abuse case — the AI independently surfaced the need for SPF and AIC referral from the description alone. That's a senior social worker's assessment, done at intake."

**For ICA / MHA attendees:**
> "For work pass appeals and home affairs cases, this is your intake triage. The reviewer gets a structured brief before they open the submission."

---

## Prompt 4: Generate the Responses

**Say this:** *"Last one. Every case needs an acknowledgement before close of business."*

**Type into Cortex Code:**
```
Draft professional acknowledgement letters for the two 
most urgent cases. Each letter should:

  - Address the applicant by name
  - Confirm receipt with the case reference number
  - Summarise in 1-2 sentences what was received
  - Explain next steps and expected response timeline
  - Provide a contact number for follow-up
  - Match the tone and formality of Singapore government correspondence
```

**Point out:**
- Two letters, agency-appropriate in tone — the PUB letter is urgent and operational, the MSF letter is careful, empathetic, and references escalated inter-agency handling
- "This is a first draft. The case officer reviews in 60 seconds, adjusts one line, sends. They're not starting from a blank page."

**Then show one more:**
```
Now draft the acknowledgement for the IRAS tax appeal 
from Ng Beng Huat.
```

> "Different agency, completely different tone — formal, technical, references the NOA, quotes the review timeline. The AI adapted. That's not a template, that's contextual understanding."

---

## The Full Picture

**Say this:** *"Let me show you end to end in one ask."*

**Type into Cortex Code:**
```
Give me a morning briefing view of all cases in 
SG_DEMO.PUBLIC_SECTOR.CITIZEN_CASES:

  - Case reference and agency  
  - Applicant name
  - AI urgency from the case description
  - Primary request in one sentence
  - Recommended first action

Sort by urgency — CRITICAL first.
```

> "That's your 8am briefing. Every case your team received, pre-read, classified, and action-recommended. The case officers open their queue and start working, not reading."

---

## The Close

> "Healthcare. Public sector. Two completely different domains, four prompts each, the same tool. The data never moved — it stayed in Snowflake, governed, auditable, in your cloud region."

> "For every person in this room: your accounts have unstructured text. Clinical notes, case files, permit applications, incident reports. The only thing separating your clients from what you've just seen is a Snowflake account and a conversation."

---

*Back to: [README — Demo Kit Overview](../README.md)*
