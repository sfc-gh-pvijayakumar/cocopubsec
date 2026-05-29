# Exercise 1: Getting Started
## Setting Up the SG_DEMO Database

**Time:** 10 minutes | **Role:** SYSADMIN or ACCOUNTADMIN

This exercise creates the `SG_DEMO` database with all tables and data used in both demos. Run it once before presenting. Re-run at any time to reset the environment.

---

> "Let's start by creating our demo environment. Two schemas — one for healthcare data, one for public sector case management."

**Run this:**

-- Create Database and Schemas
CREATE DATABASE IF NOT EXISTS SG_DEMO;
CREATE SCHEMA IF NOT EXISTS SG_DEMO.HEALTH;
CREATE SCHEMA IF NOT EXISTS SG_DEMO.PUBLIC_SECTOR;

-- Create Healthcare Tables
USE SCHEMA SG_DEMO.HEALTH;

CREATE OR REPLACE TABLE PATIENTS (
    PATIENT_ID      INT,
    NRIC            VARCHAR(9),
    FULL_NAME       VARCHAR(100),
    DATE_OF_BIRTH   DATE,
    GENDER          VARCHAR(10),
    ETHNICITY       VARCHAR(20),
    CONTACT_NUMBER  VARCHAR(15),
    ADDRESS         VARCHAR(200),
    REGISTERED_AT   VARCHAR(80),
    REGISTRATION_DATE DATE
);

CREATE OR REPLACE TABLE CLINICAL_NOTES (
    NOTE_ID             INT,
    PATIENT_ID          INT,
    VISIT_DATE          DATE,
    DEPARTMENT          VARCHAR(60),
    ATTENDING_PHYSICIAN VARCHAR(100),
    CHIEF_COMPLAINT     VARCHAR(200),
    CLINICAL_NOTE       TEXT
);

CREATE OR REPLACE TABLE LAB_RESULTS (
    RESULT_ID           INT,
    PATIENT_ID          INT,
    TEST_DATE           DATE,
    TEST_NAME           VARCHAR(100),
    VALUE               FLOAT,
    UNIT                VARCHAR(20),
    REFERENCE_LOW       FLOAT,
    REFERENCE_HIGH      FLOAT,
    FLAG                VARCHAR(5),
    ORDERING_PHYSICIAN  VARCHAR(100)
);

CREATE OR REPLACE TABLE MEDICATIONS (
    MED_ID                  INT,
    PATIENT_ID              INT,
    PRESCRIBED_DATE         DATE,
    DRUG_NAME               VARCHAR(100),
    DOSAGE                  VARCHAR(50),
    FREQUENCY               VARCHAR(50),
    DURATION_DAYS           INT,
    PRESCRIBING_PHYSICIAN   VARCHAR(100)
);

-- Insert Patient Data
INSERT INTO SG_DEMO.HEALTH.PATIENTS VALUES
(1, 'S6712345A', 'Tan Wei Ming',                    '1967-03-15', 'Male',   'Chinese', '9123 4567', 'Blk 456 Tampines Street 42 #08-123 Singapore 520456',      'Changi General Hospital',          '2018-06-10'),
(2, 'S8034521B', 'Siti Noor Aziah binte Rahman',    '1980-11-28', 'Female', 'Malay',   '9234 5678', 'Blk 12 Bedok North Avenue 4 #03-45 Singapore 460012',        'Bedok Polyclinic',                  '2019-02-14'),
(3, 'S6203718C', 'Rajesh s/o Krishnamurthy',        '1962-07-04', 'Male',   'Indian',  '9345 6789', '34 Siglap Road #02-01 Singapore 455836',                     'Singapore General Hospital',       '2015-09-20'),
(4, 'S9201234D', 'Lee Mei Ying',                    '1992-05-12', 'Female', 'Chinese', '9456 7890', 'Blk 201 Boon Lay Way #12-56 Singapore 640201',               'National University Hospital',     '2024-01-08'),
(5, 'S9845123E', 'Muhammad Hafiz bin Abdullah',     '1998-08-30', 'Male',   'Malay',   '9567 8901', 'Blk 88 Woodlands Drive 50 #06-112 Singapore 730088',         'Khoo Teck Puat Hospital',          '2025-03-15'),
(6, 'S5409876F', 'Chen Jia Wei',                   '1954-01-22', 'Male',   'Chinese', '9678 9012', '5 Nassim Hill #07-03 Singapore 258466',                      'National University Hospital',     '2022-11-05'),
(7, 'S7323456G', 'Priya d/o Subramaniam',           '1973-09-18', 'Female', 'Indian',  '9789 0123', 'Blk 19 Toa Payoh Lorong 8 #11-234 Singapore 310019',        'Tan Tock Seng Hospital',            '2016-04-30'),
(8, 'S4601234H', 'Lim Ah Kow',                     '1946-12-05', 'Male',   'Chinese', '9890 1234', 'Blk 335 Clementi Avenue 2 #04-78 Singapore 120335',          'Ng Teng Fong General Hospital',    '2020-07-12'),
(9, 'S8812345I', 'Nur Hidayah binte Ismail',        '1988-04-17', 'Female', 'Malay',   '9901 2345', 'Blk 467 Jurong West Street 41 #09-89 Singapore 640467',      'NUH Women''s Centre',               '2025-12-01'),
(10,'S7934567J', 'Wong Kok Fai',                    '1979-06-23', 'Male',   'Chinese', '9012 3456', 'Blk 712 Ang Mo Kio Avenue 6 #15-123 Singapore 560712',       'Ang Mo Kio Polyclinic',             '2021-03-18');

-- Insert Clinical Notes
INSERT INTO SG_DEMO.HEALTH.CLINICAL_NOTES VALUES
(1, 1, '2026-05-15', 'Endocrinology', 'Dr Tan Cheng Lian', 'Routine review T2DM and CKD',
'Patient: Tan Wei Ming, NRIC S6712345A, 58-year-old Chinese male. Attended 6-monthly endocrinology review at Changi General Hospital for Type 2 Diabetes Mellitus and Chronic Kidney Disease Stage 3b.

Presenting complaints: Increasing fatigue over 2 months, bilateral lower limb oedema, nocturia 3-4 times nightly. Patient admits frequent hawker food consumption including carbohydrate-rich dishes such as chicken rice and char kway teow. No exercise due to bilateral knee pain. Fair medication adherence reported.

Current medications: Metformin 1g BD (currently held given eGFR 32), Jardiance 10mg OD, Losartan 100mg OD, Amlodipine 10mg OD, Atorvastatin 40mg ON, Furosemide 40mg OD (newly added today).

Examination: BP 152/88 mmHg (elevated above target). HR 76 bpm regular. Weight 82kg (up 3kg from last visit 6 months ago). BMI 28.4. Bilateral pitting oedema to mid-calf. Reduced monofilament sensation bilateral soles - peripheral neuropathy confirmed. Chest clear. Abdomen soft, no organomegaly.

Investigations: HbA1c 9.2% (worsened from 8.4% six months ago - poor glycaemic control). eGFR 32 mL/min/1.73m2 (stable). Urine ACR 285 mg/mmol (significantly elevated from 210 three months ago - progressive nephropathy). Creatinine 185 umol/L. Potassium 4.8 mmol/L (borderline high - monitor closely given Losartan). Haemoglobin 10.2 g/dL (mild CKD anaemia).

Assessment and Plan: (1) T2DM poorly controlled - Metformin remains held. Continuing Jardiance 10mg for cardiorenal benefit. Initiating Ozempic (Semaglutide) 0.5mg weekly - patient agreeable after extensive counselling on self-injection technique and expected benefits. Dietitian referral placed for low-GI low-sodium low-phosphate diet. (2) CKD Stage 3b with progression trend in ACR - Urgent nephrology referral placed for renal replacement therapy planning discussion. Patient expressed significant distress on hearing this prognosis. Social work support offered and accepted. Folic acid 5mg OD added for CKD anaemia management. Confirmed all nephrotoxic agents avoided. (3) Hypertension not at target (152/88) - Added Furosemide 40mg OD for fluid management. Review BP at next visit in 4 weeks. (4) Peripheral neuropathy - Physiotherapy referral for balance assessment. Podiatry referral for high-risk foot care and nail trimming. Follow-up in 4 weeks or earlier if concerns.

Attending Physician: Dr Tan Cheng Lian, Senior Consultant, Endocrinology, Changi General Hospital.'),

(2, 2, '2026-05-14', 'Diabetes Centre', 'Dr Priscilla Goh', 'Diabetes review - poorly controlled, new retinopathy',
'Patient: Siti Noor Aziah binte Rahman, NRIC S8034521B, 45-year-old Malay female. Diabetes Centre review, Changi General Hospital. Background: T2DM diagnosed 2019, obesity BMI 34.2, dyslipidaemia, hypertension. Single mother with 3 children aged 6-14, works double shifts as a healthcare assistant at Tan Tock Seng, household income approximately SGD 2,500 per month.

History: Patient reports following diet plan but unable to exercise due to work commitments and fatigue. Home fasting glucose monitoring shows values between 8-12 mmol/L consistently. Reports persistent fatigue, a recent episode of bilateral blurred vision lasting 2 days that resolved spontaneously (concerning for diabetic macular oedema - needs urgent assessment), and bilateral toe tingling over past month.

Current medications: Metformin 1g BD, Sitagliptin 100mg OD, Perindopril 8mg OD, Rosuvastatin 20mg ON, Aspirin 100mg OD.

Examination: BP 138/84 mmHg. HR 88 bpm. Weight 89kg (down 1kg from last visit). BMI 34.2 (obese class II). Waist circumference 98cm (elevated cardiovascular risk). No foot ulcers. Reduced monofilament bilateral first toes. Fundoscopy: EARLY BACKGROUND DIABETIC RETINOPATHY IDENTIFIED - bilateral dot and blot haemorrhages, no neovascularisation at present.

Investigations: HbA1c 9.8% (worsened from 9.2% - trajectory concerning). Fasting blood glucose 11.2 mmol/L. Total cholesterol 5.8, LDL 3.4 mmol/L (above target of 2.6 for DM patients). eGFR 72 mL/min (adequate). Urine ACR 45 mg/mmol (NEW microalbuminuria - not present on last test). Thyroid function normal.

Assessment and Plan: (1) T2DM poorly controlled with worsening trajectory - Insulin initiation discussed at length. Patient reluctant due to needle phobia and concern about weight gain. Agreed to trial Ozempic 0.25mg SC weekly for 4 weeks, then escalate to 0.5mg. Injection technique taught with pen device. Dietitian referral for low-carbohydrate Malay diet alternatives including healthier options for nasi padang and noodle dishes. (2) EARLY BACKGROUND DIABETIC RETINOPATHY - URGENT ophthalmology referral placed today. Patient counselled extensively on progressive visual loss risk if glycaemic control not improved urgently. Patient visibly distressed - reassured that current stage is reversible with good control. (3) New microalbuminuria - Perindopril increased to 10mg OD. Recheck ACR in 3 months. (4) Financial concerns documented - Social work referral for MediFund assessment. Patient eligible for Subsidised Drug Programme for Ozempic - this will significantly reduce out-of-pocket cost. Follow-up in 6 weeks.

Attending Physician: Dr Priscilla Goh, Associate Consultant, Diabetes and Endocrinology, Changi General Hospital.'),

(3, 3, '2026-05-10', 'Cardiology', 'Dr Lim Jun Hao', 'Acute decompensated heart failure - admitted',
'Patient: Rajesh s/o Krishnamurthy, NRIC S6203718C, 62-year-old Indian male. Admitted via A&E, Singapore General Hospital, with acute decompensated heart failure. Background: Ischaemic cardiomyopathy post-anterior STEMI 2020, HFrEF with LVEF 30%, Type 2 Diabetes Mellitus, dyslipidaemia, atrial fibrillation on anticoagulation with Warfarin (last INR 2.4 one month ago).

Presenting history: 3-day history of worsening orthopnoea requiring 4 pillows, paroxysmal nocturnal dyspnoea waking him 3 times each night, and bilateral leg swelling progressing to thighs. Weight gain of 5kg over 5 days. Patient admits to dietary indiscretion at a wedding dinner 4 days ago - consumed salted fish, pickled vegetables, and multiple glasses of sugary drinks. Has not been compliant with fluid restriction (1.5L/day) or low-sodium diet for approximately 2 weeks.

Examination on admission: SpO2 88% on room air (improved to 95% on 3L O2 via nasal prongs). BP 168/94 mmHg. HR 110 bpm irregular (AF). RR 28/min. JVP raised to mandible. Bibasal crepitations to lower one-third bilaterally. Pansystolic murmur at apex (known secondary mitral regurgitation). Bilateral pitting oedema to mid-thigh. Weight 78kg vs established dry weight of 73kg.

Investigations: NT-proBNP 8,450 pg/mL (markedly elevated - severe decompensation). Troponin T 45 ng/L (mildly elevated - demand ischaemia in context of raised filling pressures). eGFR 44 mL/min (acutely down from baseline 55 - cardiorenal syndrome type 1). Sodium 131 mmol/L (dilutional hyponatraemia). Potassium 3.9 mmol/L. HbA1c 8.8% (suboptimal). ECG: atrial fibrillation with rapid ventricular response 110 bpm, LBBB pattern (established, unchanged from prior). CXR: cardiomegaly (CTR 0.62), bilateral pleural effusions, Kerley B lines, upper lobe diversion. Echo Day 2: LVEF 25% (deteriorated from last echo at 30%), moderate mitral regurgitation (worsened from mild), no pericardial effusion.

Inpatient management: IV Furosemide 80mg BD commenced - good diuretic response (output 2.5L/day). Strict fluid restriction 1L/day. Daily weights monitored at 6am. Continuous cardiac monitoring. Rate control: IV Metoprolol 5mg x2 - HR improved to 78 bpm. Metformin held for admission. Insulin sliding scale initiated for glycaemic management. Ramipril held during acute phase (renal function monitoring). Day 4 progress: weight down 4kg to 74kg, oedema improved to ankles bilaterally, SpO2 97% on room air, JVP now at clavicle. Stepping down to oral Furosemide 80mg BD.

Discharge plan: Bisoprolol 5mg OD (uptitrate to 10mg at GP review in 2 weeks if tolerated), Ramipril 5mg OD (restart - renal function to be checked at GP in 1 week), Sacubitril/Valsartan (Entresto) to replace Ramipril at outpatient cardiology review in 4 weeks if renal function stable, Spironolactone 25mg OD, Jardiance 10mg OD (resumed at discharge), Warfarin (INR target 2-3 for AF - check INR at GP in 5 days). Patient educated on daily weight monitoring - if weight increases more than 2kg in 2 days, increase Furosemide dose and call GP same day. Strict fluid (1.5L) and salt restriction reinforced with dietitian review. Cardiac rehabilitation referral placed. Social work engaged - patient lives alone, only daughter is in Australia, neighbours asked to check on him daily.

Attending Physician: Dr Lim Jun Hao, Consultant, Cardiology, Singapore General Hospital.'),

(4, 4, '2026-05-12', 'General Medicine', 'Dr Ng Wei Lin', 'Dengue fever - Day 5 monitoring',
'Patient: Lee Mei Ying, NRIC S9201234D, 34-year-old Chinese female. Day 5 dengue fever. NS1 antigen positive, dengue IgM positive. High fever 39.2 degrees C, severe myalgia, retroorbital headache, maculopapular rash trunk and extremities. Platelet trend: Day 1: 145, Day 3: 92, today Day 5: 54 (x10^9/L) - downward trajectory. Haematocrit 42% stable, no haemoconcentration. No bleeding manifestations. No warning signs at present. BP 118/72 stable, tolerating oral fluids. Paracetamol 1g QID for fever - NSAIDs strictly avoided. Monitoring for warning signs: abdominal pain, persistent vomiting, mucosal bleeding, rapid deterioration. Discharge to be considered once platelet count stable above 50 and patient tolerating oral fluids adequately. Patient and family educated on warning signs - to return immediately if any develop. Attending: Dr Ng Wei Lin, Medical Officer, General Medicine, NUH.'),

(5, 7, '2026-05-08', 'Rheumatology', 'Dr Aarthi Nair', 'Lupus flare - SLEDAI 8',
'Patient: Priya d/o Subramaniam, NRIC S7323456G, 52-year-old Indian female. Lupus clinic review, Tan Tock Seng Hospital. Background: SLE diagnosed 2016, lupus nephritis Class III on biopsy 2017, CKD Stage 2, hypertension. Current medications: Hydroxychloroquine 200mg BD, Prednisolone 5mg OD maintenance, Mycophenolate mofetil 1g BD, Ramipril 10mg OD, Amlodipine 5mg OD, calcium and Vitamin D supplementation. Today: increased fatigue, mild bilateral ankle swelling, new malar rash x 3 weeks. SLEDAI score 8 (mild flare). Anti-dsDNA 1:320 (elevated from 1:80). Complement C3 0.62 g/L (low). Creatinine 118 umol/L (up from 98 - renal involvement). Urine PCR 0.45 (up from 0.21 - worsening proteinuria). Plan: Increase Prednisolone to 20mg OD x 4 weeks then taper. Consider Mycophenolate dose increase after repeat labs in 4 weeks. Urgent renal review if creatinine continues to rise. DEXA scan booked for bone protection assessment. Monthly review. Attending: Dr Aarthi Nair, Associate Consultant, Rheumatology, TTSH.'),

(6, 8, '2026-05-05', 'Geriatric Medicine', 'Dr Jessica Tan', 'Alzheimer dementia review - sundowning and wandering',
'Patient: Lim Ah Kow, NRIC S4601234H, 78-year-old Chinese male. Memory clinic review, Ng Teng Fong General Hospital. Background: Alzheimer dementia moderate stage, Parkinson''s disease, hypertension, benign prostatic hyperplasia. MMSE today 13/30 (decline from 16/30). Wife (71, primary caregiver) reports increased agitation at night (sundowning), 2 wandering episodes requiring police assistance this month. ADLs: needs assistance with bathing, dressing, toileting. Verbal aggression increasing. Parkinson''s relatively controlled. Wife visibly exhausted - caregiver burnout screening positive. Plan: Increase Rivastigmine patch to 13.3mg/24h. Low-dose Quetiapine 12.5mg ON for nocturnal agitation discussed with wife and son - risks and benefits explained and documented. Front door alarm recommended urgently to prevent wandering. Referral to TOUCH Community Services for respite care. Caregiver support group referral. Review in 2 months with full caregiver assessment. Attending: Dr Jessica Tan, Consultant, Geriatric Medicine, NTFGH.');

-- Insert Lab Results
INSERT INTO SG_DEMO.HEALTH.LAB_RESULTS VALUES
(1,  1, '2026-05-15', 'HbA1c',         9.2,  '%',          4.0,   6.5,  'H',  'Dr Tan Cheng Lian'),
(2,  1, '2026-05-15', 'eGFR',          32.0, 'mL/min',     60.0,  120.0,'L',  'Dr Tan Cheng Lian'),
(3,  1, '2026-05-15', 'Creatinine',   185.0, 'umol/L',     64.0,  104.0,'H',  'Dr Tan Cheng Lian'),
(4,  1, '2026-05-15', 'Potassium',     4.8,  'mmol/L',     3.5,   5.1,  NULL, 'Dr Tan Cheng Lian'),
(5,  1, '2026-05-15', 'Haemoglobin',   10.2, 'g/dL',       13.0,  17.0, 'L',  'Dr Tan Cheng Lian'),
(6,  1, '2026-05-15', 'Urine ACR',    285.0, 'mg/mmol',    0.0,   3.0,  'H',  'Dr Tan Cheng Lian'),
(7,  2, '2026-05-14', 'HbA1c',         9.8,  '%',          4.0,   6.5,  'H',  'Dr Priscilla Goh'),
(8,  2, '2026-05-14', 'Fasting Glucose',11.2,'mmol/L',     3.9,   6.1,  'H',  'Dr Priscilla Goh'),
(9,  2, '2026-05-14', 'LDL Cholesterol',3.4, 'mmol/L',     0.0,   2.6,  'H',  'Dr Priscilla Goh'),
(10, 2, '2026-05-14', 'Urine ACR',     45.0, 'mg/mmol',    0.0,   3.0,  'H',  'Dr Priscilla Goh'),
(11, 3, '2026-05-10', 'NT-proBNP',    8450.0,'pg/mL',      0.0,   125.0,'H',  'Dr Lim Jun Hao'),
(12, 3, '2026-05-10', 'Troponin T',    45.0, 'ng/L',       0.0,   14.0, 'H',  'Dr Lim Jun Hao'),
(13, 3, '2026-05-10', 'eGFR',          44.0, 'mL/min',     60.0,  120.0,'L',  'Dr Lim Jun Hao'),
(14, 3, '2026-05-10', 'Sodium',       131.0, 'mmol/L',     136.0, 145.0,'L',  'Dr Lim Jun Hao'),
(15, 3, '2026-05-10', 'HbA1c',         8.8,  '%',          4.0,   6.5,  'H',  'Dr Lim Jun Hao'),
(16, 4, '2026-05-12', 'Platelet Count',54.0, 'x10^9/L',   150.0, 400.0,'L',  'Dr Ng Wei Lin'),
(17, 4, '2026-05-12', 'WBC',           3.2,  'x10^9/L',    4.0,   11.0, 'L',  'Dr Ng Wei Lin'),
(18, 4, '2026-05-12', 'Haematocrit',   42.0, '%',          36.0,  46.0, NULL, 'Dr Ng Wei Lin'),
(19, 7, '2026-05-08', 'Anti-dsDNA',    320.0,'IU/mL',      0.0,   10.0, 'H',  'Dr Aarthi Nair'),
(20, 7, '2026-05-08', 'Complement C3', 0.62, 'g/L',        0.9,   1.8,  'L',  'Dr Aarthi Nair');

-- Insert Medications
INSERT INTO SG_DEMO.HEALTH.MEDICATIONS VALUES
(1,  1, '2026-05-15', 'Empagliflozin (Jardiance)', '10mg',   'Once daily',     90,  'Dr Tan Cheng Lian'),
(2,  1, '2026-05-15', 'Semaglutide (Ozempic)',     '0.5mg',  'Once weekly SC', 90,  'Dr Tan Cheng Lian'),
(3,  1, '2026-05-15', 'Furosemide',                '40mg',   'Once daily',     30,  'Dr Tan Cheng Lian'),
(4,  2, '2026-05-14', 'Semaglutide (Ozempic)',     '0.25mg', 'Once weekly SC', 28,  'Dr Priscilla Goh'),
(5,  2, '2026-05-14', 'Perindopril',               '10mg',   'Once daily',     90,  'Dr Priscilla Goh'),
(6,  3, '2026-05-14', 'Bisoprolol',                '5mg',    'Once daily',     14,  'Dr Lim Jun Hao'),
(7,  3, '2026-05-14', 'Spironolactone',            '25mg',   'Once daily',     90,  'Dr Lim Jun Hao'),
(8,  3, '2026-05-14', 'Empagliflozin (Jardiance)', '10mg',   'Once daily',     90,  'Dr Lim Jun Hao'),
(9,  7, '2026-05-08', 'Prednisolone',              '20mg',   'Once daily',     28,  'Dr Aarthi Nair'),
(10, 8, '2026-05-05', 'Quetiapine',                '12.5mg', 'Once nightly',   60,  'Dr Jessica Tan');

-- Create Public Sector Tables and Data
USE SCHEMA SG_DEMO.PUBLIC_SECTOR;

CREATE OR REPLACE TABLE CITIZEN_CASES (
    CASE_ID             INT,
    CASE_REFERENCE      VARCHAR(40),
    SUBMISSION_DATE     DATE,
    AGENCY              VARCHAR(10),
    CASE_TYPE           VARCHAR(100),
    APPLICANT_NAME      VARCHAR(100),
    NRIC_OR_UEN         VARCHAR(20),
    PRIORITY            VARCHAR(10),
    STATUS              VARCHAR(30),
    CASE_DESCRIPTION    TEXT
);

INSERT INTO SG_DEMO.PUBLIC_SECTOR.CITIZEN_CASES VALUES
(1, 'MSF-2025-087234', '2025-03-18', 'MSF', 'ComCare Emergency Assistance', 'Hamidah binte Othman', 'S8756432H', 'HIGH', 'PENDING_REVIEW',
'I am writing to request financial assistance for my family. My name is Hamidah binte Othman, NRIC S8756432H, residing at Blk 23 Geylang Bahru #05-178 Singapore 330023. I am 38 years old and a single mother with three children aged 6, 9 and 14. My youngest has been recently diagnosed with autism spectrum disorder and attends a special education school costing $400 per month after subsidy. I was retrenched from my data entry operator job in February 2025 when my company restructured, and I have only been able to find part-time cleaning work at $9 per hour since then, which is far insufficient to cover my monthly expenses. My expenses include HDB rental arrears of $1,200 (3 months overdue), utilities $180, children school expenses $300, household food $600, and therapy and school fees for my youngest $400, totalling approximately $2,680 per month. My ex-husband has not paid maintenance for 8 months and I have filed at the Family Justice Courts (Case FC/OSS/2025/002341) but this is still pending. I have no savings remaining and have borrowed $2,000 from my brother. I am requesting ComCare emergency assistance for utilities and rental arrears, referral to a food bank, assistance with children''s educational expenses, and advice on legal aid for maintenance enforcement. Available for home visits weekdays after 2pm. Contact: 8765 4321.'),

(2, 'ICA-EP-APP-2025-449182', '2025-03-20', 'ICA', 'Employment Pass Appeal', 'TechAxis Pte Ltd', '201834567K', 'MEDIUM', 'UNDER_APPEAL',
'We are writing on behalf of TechAxis Pte Ltd (UEN 201834567K), a Singapore-registered technology consultancy with 45 employees, to formally appeal the rejection of the Employment Pass application for Mr Zhang Wei, Chinese national, for the position of Senior Data Architect, Ref EP25-04491820. The rejection reason cited qualifications and work experience not meeting the criteria for the applied position. We respectfully disagree. Mr Zhang holds an MSc in Computer Science from Tsinghua University and has 12 years of work experience in data architecture, including 7 years at Alibaba Cloud where he led a 30-person engineering team. His offered salary is SGD 12,000 per month, exceeding the EP minimum threshold. We conducted extensive local hiring over 6 months, posting on MyCareersFuture (Job ID JOB-2025-341827) and receiving 23 applications, of which only 2 candidates were shortlisted and both declined the offer due to salary expectations exceeding our budget. Mr Zhang''s niche expertise in Apache Iceberg data lakehouse architecture and real-time streaming systems is not widely available locally. His role is critical for delivery of a major Singapore financial institution project. We request a review of this decision and a meeting to present additional evidence. HR contact: Ms Lisa Tan, lisa.tan@techaxis.sg, +65 6123 4567.'),

(3, 'IRAS-NOA-2025-IT-8834521', '2025-03-22', 'IRAS', 'Income Tax Assessment Appeal', 'Ng Beng Huat', 'S6712348A', 'MEDIUM', 'PENDING_REVIEW',
'I wish to appeal against my 2024 income tax assessment (NOA Reference IRAS-NOA-2025-IT-8834521) showing chargeable income of $185,000. I believe this is incorrect as it includes a one-time critical illness insurance payout that is exempt from income tax under Section 13(1)(l) of the Income Tax Act. In March 2024 I received $45,000 from my Prudential PruLife policy (Policy No 12345678) following a confirmed diagnosis of Stage 2 colorectal cancer at Singapore General Hospital on 15 February 2024. This amount appears to have been included in my assessed income in error, possibly because my employer Global Finance Pte Ltd (UEN 199934561M) included it in my IR8A. My actual taxable income should be approximately $140,000: employment income $132,000, bank interest $4,200, CDP dividends $3,800. I am attaching my Prudential policy certificate, the critical illness benefit discharge letter, the SGH medical report, and an amended IR8A from my employer confirming the error. If a refund is due (estimated $6,300 based on the IRAS tax calculator), please credit to my PayNow-NRIC registered account. Contact: ng.benghuat@gmail.com or 9876 5432.'),

(4, 'LTA-TRAFFIC-2025-RT-337841', '2025-03-14', 'LTA', 'Traffic Camera Records Request', 'David Lim Wee Kiat', 'S7912345B', 'LOW', 'NEW',
'I wish to request traffic camera records relating to a road incident on 14 March 2025 at approximately 7:45am on the Pan-Island Expressway eastbound, between the Clementi Road and Queensway exits. I was travelling in my Honda Jazz SLK4521P at approximately 90 km/h in the second lane from the right. The Mercedes C200 SKW8834T ahead braked suddenly without warning and I could not stop in time, making contact at estimated 15-20 km/h. A yellow construction lorry with no readable plate had cut into our lane from the left immediately before the Mercedes braked. I believe this lorry caused the sudden braking but it sped off. Damage to my vehicle: front bumper cracked, bonnet dented, airbag deployed. Mercedes: rear bumper dented, boot unable to close. No driver injuries, but the Mercedes passenger, an elderly female, was conveyed by ambulance to NUH complaining of neck pain. Police report lodged at Queensway NPC, Report No QW-2025-031402. My insurer NTUC Income (Policy A12345678) requires camera footage to determine liability. I am willing to pay the administrative fee. Contact: David Lim Wee Kiat, 9123 4567, davidlim.wk@gmail.com.'),

(5, 'PUB-EMERGENCY-2025-W-229871', '2025-03-20', 'PUB', 'Emergency Water Infrastructure', 'Tan Ah Moey', 'S6234512C', 'CRITICAL', 'ESCALATED',
'EMERGENCY REPORT: Major water pipe burst at Blk 789 Pasir Ris Drive 10 discovered at approximately 11pm on 20 March 2025. Water is flooding the void deck, first floor corridor, and has begun entering ground floor units. Approximately 20 units on the first floor across Blk 789 to 793 are affected. Water pressure in all 5 blocks has dropped to near zero. I am resident chairman Tan Ah Moey, contact 9111 2222. ARC Town Council has been alerted (Ref TC-2025-033421) but confirmed this is a PUB main pipe issue outside estate infrastructure scope. Three elderly residents aged 78, 82 and 84 are stranded on the first floor of Blk 789 and cannot exit safely due to flooding. One resident, Mr Govindasamy at #01-345, is a HOME DIALYSIS PATIENT who requires water for his dialysis session tonight - this is medically urgent. SCDF has been contacted but advised this is a utility emergency. Multiple calls to PUB hotline have exceeded 45 minute wait time. Police are present and assisting with attempted evacuation. REQUESTING IMMEDIATE emergency repair crew and temporary water supply. This is a critical situation with risk to vulnerable residents.'),
(6, 'MSF-PROTECTION-2025-EA-003421', '2025-03-19', 'MSF', 'Elder Abuse Referral', 'Nurul Huda (Toa Payoh FSC)', 'S4501234Z', 'URGENT', 'URGENT',
'I am a social worker at Toa Payoh Family Service Centre writing to refer an elder abuse case for urgent inter-agency response. Subject: Mr Lim Boon Seng, 79 years old, NRIC S4501234Z, Blk 55 Toa Payoh Lorong 5 #02-123 Singapore 310055. Referred by a concerned neighbour. During home visit on 18 March 2025 we observed: (1) Mr Lim appeared malnourished and dehydrated with soiled clothing. (2) Home in significantly unsanitary condition with expired food and evidence of rodent activity. (3) Mr Lim disclosed that his adult son, who resides with him, has been taking his CPF payouts and monthly pension totalling approximately $1,800 per month, leaving Mr Lim with less than $50 for food and personal expenses. (4) Mr Lim showed bruising on his left forearm which he initially attributed to a fall but subsequently disclosed was caused when his son pushed him during an argument about money one week prior. Mr Lim is strongly reluctant to report to police due to fear and not wanting to break up the family. He has no other immediate family support in Singapore. We are requesting: (1) SPF referral to investigate suspected elder abuse and financial exploitation, (2) AIC referral for befriending and regular welfare monitoring, (3) Legal advice on LPA revocation and financial protection measures, (4) Assessment for safe temporary accommodation if situation escalates. Case social worker: Ms Nurul Huda, nurul.huda@tptpayohfsc.org.sg, 6253 1234.');

-- Validate the Setup
SELECT 'PATIENTS'       AS table_name, COUNT(*) AS rows FROM SG_DEMO.HEALTH.PATIENTS       UNION ALL
SELECT 'CLINICAL_NOTES'                          , COUNT(*)          FROM SG_DEMO.HEALTH.CLINICAL_NOTES  UNION ALL
SELECT 'LAB_RESULTS'                             , COUNT(*)          FROM SG_DEMO.HEALTH.LAB_RESULTS     UNION ALL
SELECT 'MEDICATIONS'                             , COUNT(*)          FROM SG_DEMO.HEALTH.MEDICATIONS     UNION ALL
SELECT 'CITIZEN_CASES'                           , COUNT(*)          FROM SG_DEMO.PUBLIC_SECTOR.CITIZEN_CASES
ORDER BY 1;



--*Next: [Exercise 2 — Healthcare AI Analytics](exercise-2-healthcare-ai-analytics.md)*
