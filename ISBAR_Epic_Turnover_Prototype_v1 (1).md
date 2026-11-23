# ISBAR RN Intershift Handoff / Turnover Prototype
## Programmer-Facing Epic SmartPhrase / SmartText Build Draft
Version 1.0

Purpose: one-click nurse-to-nurse handoff that auto-pulls as much already-charted Epic data as possible. Unknown local mappings are explicitly flagged rather than invented.

## Proposed SmartPhrase
`.ISBARTURNOVER`

## Build rules
AUTO = pull from chart.
AUTO + VERIFY = pull automatically, nurse confirms current/high-risk data.
CONDITIONAL = show only when relevant.
SMARTLIST = discrete nurse choice.
FREE TEXT = nursing judgment.
MISSING DATA FLAG = expected handoff element not found.

---

# CLEAN COPY/PASTE PROTOTYPE

@FNAME@ @LNAME@ | @AGE@ | @SEX@ | Room @ROOMBED@ | @ISOLATION@
**CODE STATUS:** @CODESTATUS@
**ALLERGIES:** @ALLERGY@
**ADMITTED:** @ADMITDT@   **LOS:** @RRHLOS@
**PRIMARY DIAGNOSIS:** @PRIMARYDIAGNOSIS@

================================================================
I | INTRODUCTION / IMMEDIATE SAFETY
================================================================

**Patient:** @FNAME@ @LNAME@, @AGE@, @SEX@, Room @ROOMBED@
**Isolation / Precautions:** @ISOLATION@
**Code Status:** @CODESTATUS@
**Allergies:** @ALLERGY@

**Language / Interpreter / Communication Needs:**
***LOCAL EPIC MAPPING REQUIRED***
***IF BLANK: REVIEW LANGUAGE / INTERPRETER / COMMUNICATION NEEDS***

================================================================
S | CURRENT SITUATION
================================================================

**Primary Diagnosis / Reason for Admission:** @PRIMARYDIAGNOSIS@

**Hospital Problem List:**
@HPROBL@

**Clinical Trajectory:** {YES:22}

**Most Recent Vital Signs:**
@VITALSM@

**Tmax (24 hr):**
@TMAX(24)@

**Current Cardiac Rhythm / Telemetry:**
@FLOWDATETIME(2362)@

**Current Respiratory / Oxygen Status:**
@FLOW(9)@
@FLOW(71428)@
@FLOW(10)@
@FLOW(1785)@
@FLOW(1057)@
@FLOW(1787)@
@FLOW(15622)@
@FLOW(1788)@
@FLOW(1058)@
@FLOW(1789)@

**Outgoing RN Primary Concern / Watch Item:**
***

**Significant Change This Shift:**
***

================================================================
B | RELEVANT BACKGROUND
================================================================

**Admission Date:** @ADMITDT@
**Length of Stay:** @RRHLOS@

**Hospital Problems:**
@HPROBL@

**Relevant Social History:**
@SOCHXP@

**Diet:** @IPDIET@
**Glycemic Control:** @IPACCUCHECK@
**Most Recent Hgb A1c:** @LASTHBA1C@

**BM / Stool Over Last 72 hr:**
@IPFLOW(72:5693)@

**Intake / Output Balance:**
@IOBRIEF@

================================================================
A | CURRENT ASSESSMENT
================================================================

-------------------- NEURO --------------------

**Level of Consciousness:** @FLOW(1232)@
**Orientation:** @FLOW(1233)@
**Speech:** @FLOW(1234)@
**NIHSS:** @FLOW(95911)@

***IF NEURO DATA ARE BLANK OR OUTDATED: REVIEW CURRENT NEURO STATUS***

-------------------- CARDIAC --------------------

**Telemetry / Rhythm:** @FLOWDATETIME(2362)@
**Most Recent Vital Signs:** @VITALSM@
**Cardiac Concern / Change:** ***

-------------------- RESPIRATORY --------------------

@FLOW(9)@
@FLOW(71428)@
@FLOW(10)@
@FLOW(1785)@
@FLOW(1057)@
@FLOW(1787)@
@FLOW(15622)@
@FLOW(1788)@
@FLOW(1058)@
@FLOW(1789)@

**Oxygen Device / Therapy:** {YES:60810}
**Chest Tube / Advanced Respiratory Device:** ***LOCAL EPIC CONDITIONAL MAPPING REQUIRED***

-------------------- GI / GU --------------------

**GI:** @FLOW(1277)@
**GU:** @FLOW(1320)@
**Diet:** @IPDIET@
**Glycemic Control:** @IPACCUCHECK@
**BM / Stool:** @IPFLOW(72:5693)@
**I/O Balance:** @IOBRIEF@
**Foley Catheter:** @FLOW(86113)@

-------------------- MOBILITY / FALL RISK --------------------

**Mobility / Functional Status:**
@FLOW(61030)@
@FLOW(61033)@

**Activity / Functional Timestamp:** @FLOWDATETIME(14)@
**Schmid Fall Score:** @FLOW(7459)@
**Assistive Device / Level of Assistance:** ***LOCAL EPIC MAPPING REQUIRED***

-------------------- SKIN --------------------

**Skin Characteristics:** @FLOW(69862)@
**Braden Score:** @FLOW(1302)@
**Active Wounds / Pressure Injuries:** ***LOCAL EPIC CONDITIONAL MAPPING REQUIRED***

-------------------- PAIN --------------------

**Pain Documentation, Last 24 hr:** @IPFLOW(24:1352)@
**PRN Medications:** @RRPRNMEDS@
**Pain / Symptom Follow-up Needed:** ***

-------------------- LINES / DRAINS / ACCESS --------------------

**Peripheral IV:** @FLOW(7637)@
**Central Line:** @FLOW(60209)@
**Foley Catheter:** @FLOW(86113)@
**Other Active Lines / Drains / Tubes:** ***LOCAL EPIC LDA MAPPING REQUIRED***

***VERIFY ACTIVE ACCESS / LINES / DRAINS / TUBES***

-------------------- LABS --------------------

**CBC / Chemistry Trends:**
@LABRCNT(wbc:7,hgb:7,hct:7,plt:7,na:7,k:7,mg:7,phos:7,ca:7,cl:7,bun:7,cr:7,egfr:7,fbs:7,co2:7)@

**Focused / High-Risk Labs:**
@LABRCNT(lactate:7,bnp:7,trop:7)@

**Abnormal / Trending Lab Concern:** ***

-------------------- MEDICATION / TREATMENT --------------------

**PRN Medications:** @RRPRNMEDS@
**Treatment Team:** @RRTREATTEAM@
**Active Continuous Infusions / IV Fluids:** ***LOCAL EPIC MAR / INFUSION MAPPING REQUIRED***
**High-Risk / Time-Sensitive Medication Concern:** ***

================================================================
R | RECOMMENDATION / NEXT SHIFT
================================================================

**Priority 1:** ***
**Priority 2:** ***
**Priority 3:** ***

**Pending Labs:** ***LOCAL EPIC MAPPING REQUIRED***
**Pending Tests / Imaging:** ***LOCAL EPIC MAPPING REQUIRED***
**Pending Procedures:** ***LOCAL EPIC MAPPING REQUIRED***

**Active Consults / Follow-up:**
***LOCAL EPIC MAPPING REQUIRED***
@RRTREATTEAM@

**Medication / Treatment Requiring Follow-up:** ***
**Needs Reassessment:** ***
**Discharge Plan / Barriers:** ***LOCAL EPIC CASE MANAGEMENT / DISCHARGE MAPPING REQUIRED***
**Language / Interpreter / Health-Literacy Needs:** ***LOCAL EPIC MAPPING REQUIRED***
**Outgoing RN Recommendation / What I Am Watching:** ***

================================================================
CLOSE THE LOOP
================================================================

**Receiving RN Questions Addressed:** {YES:60896}
**Immediate Priorities Reviewed:** {YES:60896}
**Outstanding Concern Requiring Clarification:** ***

**Handoff completed by:** @ME@
@TD@ @NOW@

---

# PROGRAMMER / INFORMATICS BUILD MAP

| Clinical Element | Desired Behavior | Existing Tool / Known Source | Build Note |
|---|---|---|---|
| Patient name | AUTO | `@FNAME@ @LNAME@` | Existing |
| Age / sex | AUTO | `@AGE@ @SEX@` | Existing |
| Room / bed | AUTO | `@ROOMBED@` | Existing |
| Isolation | AUTO + VERIFY | `@ISOLATION@` | Existing |
| Code status | AUTO + VERIFY | `@CODESTATUS@` | High-risk verification |
| Allergies | AUTO + VERIFY | `@ALLERGY@` | High-risk verification |
| Admission date | AUTO | `@ADMITDT@` | Existing |
| Length of stay | AUTO | `@RRHLOS@` | Existing |
| Primary diagnosis | AUTO | `@PRIMARYDIAGNOSIS@` | Existing |
| Problem list | AUTO | `@HPROBL@` | Existing |
| Social history | AUTO | `@SOCHXP@` | Existing |
| Clinical trajectory | SMARTLIST | `{YES:22}` | Existing: worsening / improving / unchanged |
| Vitals | AUTO + VERIFY | `@VITALSM@` | Prefer most recent valid set |
| Tmax | AUTO | `@TMAX(24)@` | Existing |
| Telemetry/rhythm | AUTO + VERIFY | `@FLOWDATETIME(2362)@` | Verify local row/currentness |
| LOC | AUTO | `@FLOW(1232)@` | Existing |
| Orientation | AUTO | `@FLOW(1233)@` | Existing |
| Speech | AUTO | `@FLOW(1234)@` | Existing |
| NIHSS | CONDITIONAL AUTO | `@FLOW(95911)@` | Hide if not applicable |
| O2 therapy | SMARTLIST / AUTO if local source found | `{YES:60810}` | Existing oxygen therapy list |
| GI | AUTO | `@FLOW(1277)@` | Existing |
| GU | AUTO | `@FLOW(1320)@` | Existing |
| Diet | AUTO | `@IPDIET@` | Existing |
| Glycemic control | AUTO | `@IPACCUCHECK@` | Existing |
| Hgb A1c | AUTO | `@LASTHBA1C@` | Existing |
| Stool/BM | AUTO | `@IPFLOW(72:5693)@` | Existing |
| I/O | AUTO | `@IOBRIEF@` | Existing |
| Mobility | AUTO | `@FLOW(61030)@`, `@FLOW(61033)@` | Existing |
| Fall score | AUTO + VERIFY | `@FLOW(7459)@` | Schmid legacy mapping |
| Skin | AUTO | `@FLOW(69862)@` | Existing |
| Braden | AUTO | `@FLOW(1302)@` | Existing |
| Pain | AUTO | `@IPFLOW(24:1352)@` | Existing |
| Peripheral IV | CONDITIONAL AUTO + VERIFY | `@FLOW(7637)@` | Hide if none |
| Central line | CONDITIONAL AUTO + VERIFY | `@FLOW(60209)@` | Hide if none |
| Foley | CONDITIONAL AUTO + VERIFY | `@FLOW(86113)@` | Hide if none |
| Routine labs | AUTO | `@LABRCNT(...)@` | Existing |
| Lactate/BNP/Troponin | CONDITIONAL AUTO | `@LABRCNT(lactate:7,bnp:7,trop:7)@` | Existing |
| PRN medications | AUTO | `@RRPRNMEDS@` | Existing |
| Treatment team | AUTO | `@RRTREATTEAM@` | Existing |
| Language/interpreter | AUTO + MISSING FLAG | Local mapping required | Required project element |
| Wounds | CONDITIONAL AUTO | Local mapping required | Do not invent source |
| Active infusions | CONDITIONAL AUTO + VERIFY | Local MAR mapping required | Important for turnover |
| Pending labs/tests | AUTO + VERIFY | Local mapping required | Prefer true pending items |
| Discharge barriers | AUTO + VERIFY | Local CM mapping required | Required project element |
| RN primary concern | FREE TEXT | `***` | Human judgment |
| Shift change | FREE TEXT | `***` | Human judgment |
| Next-shift priorities | FREE TEXT | `***` | 1-3 priorities |
| Close-the-loop | SMARTLIST | `{YES:60896}` | Existing yes/no list |

---

# RECOMMENDED BUILD BEHAVIOR

1. Nurse selects the note or inserts `.ISBARTURNOVER`.
2. Epic renders all available chart-derived information.
3. Empty optional sections are hidden where technically possible.
4. Missing required handoff elements show a visible completion prompt.
5. High-risk elements display chart data but remain marked for verification.
6. Cursor/navigation should jump only to unresolved SmartLists, missing-data prompts, and free-text judgment fields.
7. Outgoing RN reviews, fills unresolved items, then uses the output for handoff.
8. Receiving RN closes the loop by confirming questions and immediate priorities.

## Keep human-generated
- Primary concern / watch item
- Significant change this shift
- Clinical interpretation when needed
- Next-shift priorities
- Treatment requiring follow-up
- Reassessment priorities
- Final recommendation / what I am watching

## Local Epic work still required
- Language / interpreter / communication source
- Active wounds / pressure injuries
- Dynamic LDA list
- Continuous infusion / IV-fluid pull
- Pending orders, labs, imaging, procedures
- Active consults if treatment-team data are insufficient
- Case-management / discharge-barrier fields
- Conditional display rules
- Most-recent-valid-value rules
- Missing-data flag behavior
