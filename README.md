# NearCrisis
A prototype of an application able to prevent burn out by asking questions to the users and make a resume to make a final score that he could see to know if he should  consult a psychologist or not.
# NearCrisis
 
**A mobile app that helps people notice the early signs of burnout before they reach a crisis.**
 
Every day, NearCrisis asks 2 short questions (under 30 seconds). At the end of each week, it builds a burnout score. Every month, it reviews the trend and, when needed, suggests talking to a health professional.
 
>  NearCrisis is a well-being and self-assessment tool. It is **not** a medical device and does **not** diagnose burnout.
> If you are in distress in France, call **3114** (free, 24/7). In an emergency, call **15** or **112**.
 
---
 
## How it works
 
```
Daily questions (2/day)  →  Weekly score (0–100)  →  Monthly review  →  Recommendation
                                     │
                                     └──→ Immediate signals (sharp deterioration, distress)
```
 
- **Validated questionnaire:** the score is based on the [Copenhagen Burnout Inventory](docs/scoring-methodology.md) (personal and work-related burnout, 13 items). The items are spread across the week.
- **Weekly score:** an average per subscale, with indicative bands (low / moderate / high / very high).
- **Monthly review:** the average and trend over the last 4 weeks, with explicit rules for recommending a consultation.
- **Safety first:** support resources are always one tap away, and some signals are raised immediately instead of waiting for the monthly review.
 
See [docs/scoring-methodology.md](docs/scoring-methodology.md) for the full scoring rules and their limitations.
 
## Tech stack
 
| Layer | Technology |
|---|---|
| Mobile app (iOS / Android) | React Native + Expo, TypeScript |
| API | Node.js + TypeScript |
| Database | PostgreSQL (Prisma) |
| Scoring engine | Pure TypeScript package, fully unit-tested |
| CI | GitHub Actions |
 
## Repository structure
 
```
nearcrisis/
├── apps/
│   ├── mobile/          # React Native + Expo app
│   └── api/             # Node.js API
├── packages/
│   ├── scoring/         # Scoring engine (pure, deterministic, 100% tested)
│   └── shared/          # Shared types and validation schemas
└── docs/
    ├── scoring-methodology.md
    └── adr/             # Architecture Decision Records
```
 
## Roadmap
 
- [x] Project framing and repository structure
- [x] Scoring methodology (draft)
- [ ] Scoring engine (`packages/scoring`) + tests
- [ ] Data model and API
- [ ] Mobile app: daily questions, weekly score, history chart, support resources
- [ ] Monthly review and recommendation
- [ ] Phase 2: trusted contact (with explicit consent)
 
## Privacy
 
NearCrisis handles health-related data. The design follows GDPR principles: explicit consent, data minimisation, encryption, and the right to erasure. A dedicated document (`docs/security-gdpr.md`) will detail these choices.
 
## Status
 
 Early development. This project is a personal project by Kelyan Dimitri, a Computer Science student at ECE Paris.
 