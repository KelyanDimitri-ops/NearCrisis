# Scoring Methodology
 
> **Status:** Draft v0.1. The thresholds below are provisional and must be reviewed before any real-world use.
> **Scope:** This document defines how NearCrisis turns daily answers into weekly and monthly burnout scores, and when the app recommends seeing a health professional.
 
NearCrisis is a **well-being and self-assessment tool**. It does not diagnose burnout or any other condition. All wording shown to users must reflect this (see [§8](#8-wording-rules)).
 
---
 
## 1. Instrument: Copenhagen Burnout Inventory (CBI)
 
The score is based on the **Copenhagen Burnout Inventory** (Kristensen, Borritz, Villadsen & Christensen, *Work & Stress*, 2005).
 
Why the CBI:
 
| Criterion | CBI | Maslach (MBI) | Oldenburg (OLBI) |
|---|---|---|---|
| Free to use | Yes | No (commercial licence) | Yes |
| Core concept | Fatigue / exhaustion | Exhaustion, cynicism, efficacy | Exhaustion, disengagement |
| Short, simple items | Yes (19 items) | 22 items | 16 items |
| Subscales usable separately | Yes | Partly | Partly |
 
The CBI has three subscales:
 
| Subscale | Items | Used in MVP |
|---|---|---|
| Personal burnout (P) | 6 | Yes |
| Work-related burnout (W) | 7 | Yes |
| Client-related burnout (C) | 6 | No (optional module later, only relevant for people who work with clients/patients/students) |
 
The MVP therefore uses **13 items**.
 
## 2. Items and answer scales
 
Each answer is converted to a value from 0 to 100.
 
| Frequency scale (F) | Degree scale (D) | Value |
|---|---|---|
| Always | To a very high degree | 100 |
| Often | To a high degree | 75 |
| Sometimes | Somewhat | 50 |
| Seldom | To a low degree | 25 |
| Never / almost never | To a very low degree | 0 |
 
| ID | Item | Scale | Reversed |
|---|---|---|---|
| P1 | How often do you feel tired? | F | |
| P2 | How often are you physically exhausted? | F | |
| P3 | How often are you emotionally exhausted? | F | |
| P4 | How often do you think: "I can't take it anymore"? | F | |
| P5 | How often do you feel worn out? | F | |
| P6 | How often do you feel weak and susceptible to illness? | F | |
| W1 | Do you feel worn out at the end of the working day? | F | |
| W2 | Are you exhausted in the morning at the thought of another day at work? | F | |
| W3 | Do you feel that every working hour is tiring for you? | F | |
| W4 | Do you have enough energy for family and friends during leisure time? | F | **Yes** (value = 100 − answer) |
| W5 | Is your work emotionally exhausting? | D | |
| W6 | Does your work frustrate you? | D | |
| W7 | Do you feel burnt out because of your work? | D | |
 
**Language:** the app UI is in French. Use a published French translation of the CBI if one is available; otherwise follow a forward/back-translation process and document it in an ADR.
 
**"Work" for students:** "work" includes studies. This must be stated during onboarding.
 
## 3. Daily collection (rotation)
 
Each item is asked **once per week**, using a fixed rotation. This gives 2 questions a day, plus 1 on Sunday, which leaves room for the weekly review screen.
 
| Day | Questions |
|---|---|
| Monday | P1, W1 |
| Tuesday | P2, W2 |
| Wednesday | P3, W3 |
| Thursday | P4, W4 |
| Friday | P5, W5 |
| Saturday | P6, W6 |
| Sunday | W7 + weekly review |
 
Rules:
- **Week** = Monday 00:00 → Sunday 23:59, in the user's local time zone.
- **Recall window:** each question is introduced with *"Over the past 7 days…"*.
- **Missed days:** unanswered questions carry over to the next day, within the same week only, with a maximum of 4 questions per day. Items still unanswered at the end of the week count as missing.
- **The rotation stays fixed** in the MVP so that weeks can be compared.
 
## 4. Weekly score
 
For each subscale:
 
```
subscale_score = mean(values of the answered items in that subscale)
```
 
A subscale score is **valid** only if at least **2/3 of its items** were answered (P: ≥ 4 of 6, W: ≥ 5 of 7). This is a NearCrisis rule, not part of the original CBI.
 
```
weekly_score = mean(valid subscale scores)
```
 
If no subscale is valid, the week is marked **incomplete**: no score is computed and it is excluded from the monthly review.
 
### Indicative bands
 
The CBI has **no official clinical cut-off**. A score of **50** is commonly used in research as a "high burnout" cut-point. As a reference, the Danish reference population has a mean of about 33 on personal burnout. NearCrisis uses the following bands for display only:
 
| Score | Band | Colour (UI) |
|---|---|---|
| 0–24 | Low | Calm green |
| 25–49 | Moderate | Soft yellow |
| 50–74 | High | Soft orange |
| 75–100 | Very high | Muted coral (never bright red) |
 
## 5. Monthly review
 
The monthly review covers the **last 4 complete weeks** (a rolling window, computed on the last Sunday of the calendar month).
 
```
monthly_score = mean(weekly_score of the complete weeks)   # requires ≥ 3 complete weeks
trend         = slope of a linear fit of weekly_score over the weeks (points/week)
```
 
### Recommendation rule (provisional)
 
The app **recommends talking to a health professional** if at least one of these is true:
 
| Rule | Condition |
|---|---|
| R1 | `monthly_score ≥ 50` |
| R2 | At least 3 of the 4 weeks have a subscale score ≥ 50 |
| R3 | `monthly_score ≥ 40` **and** `trend ≥ +5` points/week |
 
Otherwise, the app shows the monthly summary without a recommendation.
 
## 6. Immediate signals (not delayed to the monthly review)
 
Some signals must not wait for the end of the month:
 
| Signal | Condition | App response |
|---|---|---|
| S1 – Distress item | P4 ("I can't take it anymore") answered *Always* or *Often* | Show support resources immediately, in a non-blocking way |
| S2 – Very high week | `weekly_score ≥ 75` | Weekly review includes a recommendation to talk to a professional, plus resources |
| S3 – Sharp deterioration | `weekly_score` − mean of the previous 3 complete weeks ≥ **+20** | Same as S2 |
 
## 7. Safety
 
- **Support resources are always reachable** from the home screen, whatever the score: **3114** (French national suicide prevention line, 24/7, free), **15 / 112** (emergencies), and the user's own doctor.
- **The CBI does not assess suicide risk.** NearCrisis does not attempt to assess it either. Adding such screening would require clinical oversight and is out of scope.
- **Trusted contact** (phase 2, not in MVP): the eligibility rules will be defined in a separate document. They will be built on S2/S3 and repeated R1, with explicit consent from both the user and the contact, and confirmation by the user before any message is sent.
 
## 8. Wording rules
 
| Do | Don't |
|---|---|
| "Your answers suggest that talking to a health professional could help." | "You are burnt out." / "You have burnout." |
| "Your score this week is in the high range." | "Your burnout level is dangerous." |
| "Here are some people you can talk to." | Any wording that sounds like a diagnosis or prescription |
 
## 9. Known limitations
 
1. **Adapted administration:** the CBI was validated as a single questionnaire with no time window. Splitting it across the week and adding a 7-day recall window are NearCrisis adaptations and have not been validated.
2. **Thresholds are provisional:** R1–R3 and S1–S3 are design choices based on the commonly used 50 cut-point. They must be reviewed with a health professional.
3. **Not a diagnosis:** the CBI measures fatigue and exhaustion. It is not a medical diagnosis of burnout.
4. **Self-report bias:** scores depend on the honesty and consistency of the answers.
 
## 10. Implementation notes (`packages/scoring`)
 
The scoring engine is a **pure TypeScript package**: no I/O and no database access, deterministic, and 100% unit-tested.
 
```ts
type ScaleType = 'frequency' | 'degree';
type Subscale = 'personal' | 'work';
 
interface Item { id: string; subscale: Subscale; scale: ScaleType; reversed: boolean; }
interface Answer { itemId: string; value: 0 | 25 | 50 | 75 | 100; answeredAt: string; }
 
function itemScore(item: Item, answer: Answer): number;
function weeklyScore(items: Item[], answers: Answer[]): WeeklyResult;      // subscales, overall, complete flag
function monthlyReview(weeks: WeeklyResult[]): MonthlyResult;              // score, trend, recommendation + triggered rules
function immediateSignals(current: WeeklyResult, previous: WeeklyResult[], answers: Answer[]): Signal[];
```
 
Minimum test cases:
- the reversed item W4 (Always → 0, Never → 100);
- subscale validity at the 2/3 boundary (3/6 is invalid, 4/6 is valid);
- an incomplete week excluded from the monthly review;
- each rule R1, R2, R3, S1, S2 and S3 just below and just above its threshold;
- fewer than 3 complete weeks → no monthly recommendation.
 
## References
 
- Kristensen, T. S., Borritz, M., Villadsen, E., & Christensen, K. B. (2005). The Copenhagen Burnout Inventory: A new tool for the assessment of burnout. *Work & Stress*, 19(3), 192–207.
- National Research Centre for the Working Environment (NFA, Denmark): CBI questionnaire, scoring and normative data.
 