AI-assisted cardiac screening and specialist referral platform for Bangladesh | Aethermind 2026 | SDG 3.4

# Hridayu (হৃদায়ু)

AI-assisted cardiac screening and specialist referral for every district of Bangladesh.

*Hrid (heart) + Ayu (lifespan)*

> Aethermind 2026 · The National Innovation Challenge · Category: Medical & Healthcare · **UN SDG Target 3.4**

---

## Quick links

| | |
|---|---|
| Frontend prototype (live) | [https://hridayu.vercel.app/] |
| Lean Canvas / Pitch Deck (PDF) | [https://drive.google.com/file/d/1zJwenGpl7gmeT-xQBJaH1ojJ2jQUf87Y/view?usp=sharing] |
| 3-minute video pitch | [https://youtu.be/x6d4YYiXBzk?si=nKAvrPj6WOYgMrua] |

---

## Project status (please read)

This repository follows the Aethermind 2026 rules on code timing.

| Phase | Dates | What this repo contains |
|---|---|---|
| Round 1 | Nov 25 – Dec 5, 2026 | Static frontend prototype and documentation **only** |
| Build phase | Dec 11 (12:00 PM) – Dec 20, 2026 | Backend, database, API and AI code are written here for the first time, with commits on at least 8 of 10 days |
| Demo Day | Dec 21, 2026 | Code freeze at 02:00 PM |

**No backend, database or AI/ML code exists in this repository before Dec 11, 2026, 12:00 PM.**
Everything described below as "planned" has not been built yet.

---

## The problem

Heart disease is the leading cause of death in Bangladesh, and cardiac care is concentrated in Dhaka.

- Heart attack (17.45%) and heart disease (3.67%) together caused **21.12% of all deaths in 2022** (BBS).
- An estimated **283,800 people died of cardiovascular disease in 2024**, and hypertension contributed to 52% of those deaths.
- Bangladesh has about **5.7 cardiologists per million people**, and most specialised cardiac centres are in Dhaka.
- Non-communicable diseases cause 71% of deaths, but only 4.2% of the health budget goes to the sector.

A patient at a district clinic can get a cardiac scan, but there is often nobody nearby who can read it in time.

## Our solution

Hridayu is a web platform that helps clinics screen cardiac scans with AI and refer the right patients to a cardiologist quickly.

1. **Upload:** a technician or GP uploads a cardiac MRI series from any browser.
2. **AI screening:** a hybrid deep-learning model analyses the full series and returns a Normal / Sick prediction with a confidence score.
3. **Explain and triage:** a Grad-CAM heatmap shows what the model focused on, and the case is flagged Red, Amber or Green.
4. **Specialist review:** Red and Amber cases are sent to a partner cardiologist for tele-consultation and confirmation.
5. **Follow-up:** the patient receives a clear report and follow-up reminders.

**The AI assists, and the doctor decides.** Low-confidence cases always go to a doctor.

> **Disclaimer:** Hridayu is a competition prototype and screening-support concept. It is not a medical device and must not be used for clinical decisions.

---

## Research foundation

Hridayu builds on our 2026 B.Sc. thesis, *An Efficient Hybrid Deep Learning Model to Detect Heart Disease using MRI Scans*, completed at the Department of CSE, BRAC University.

| Item | Result |
|---|---|
| Dataset | 2,879 cardiac MRI series |
| Architecture | EfficientNetB0 per-frame features + temporal head (BiLSTM, BiGRU or multi-head self-attention) |
| Best test accuracy | 84.13% |
| Best sensitivity | 90.68% |
| Best ROC-AUC | 0.933 |
| Explainability | Grad-CAM |

The best accuracy and best sensitivity come from different model heads, so Hridayu is designed as a screening and triage aid rather than a diagnostic tool.

**Code ownership and competition rules:** no thesis code or trained model is included in this repository. The model will be re-implemented and retrained from scratch during the Dec 11–20 build window.

---

## Planned architecture

```
Web app (React, Vercel)
        |
   REST API + auth
        |
AI inference service (Python, TensorFlow / Keras)
        |
PostgreSQL + file storage (de-identified data only)
```

- **Frontend:** clinic upload, triage view, cardiologist dashboard, patient report.
- **API:** case management, roles, referral workflow, report generation.
- **AI service:** preprocessing and quality checks, hybrid deep-learning model, Grad-CAM heatmaps, triage rules.
- **Data:** public, de-identified datasets only. No real patient data is used in the demo.

## Business model (summary)

Pay-per-screen fee for diagnostic centres and hospitals, plus a commission on tele-consult fees. Prices are launch assumptions to be validated in pilots. Full details are in the pitch deck.

---

## UN SDG alignment

**SDG Target 3.4:** reduce premature mortality from non-communicable diseases by one third by 2030 (Indicator 3.4.1).

Hridayu shortens the time between a scan and a specialist decision. We plan to measure:

- Time from scan to specialist opinion for Red cases (target: under 24 hours)
- Share of Red cases seen by a cardiologist within 48 hours
- Patients screened outside Dhaka and districts reached

---

## Team

| Name | Role | GitHub |
|---|---|---|
| Samiya Islam Oishee | Team Leader | [@samiyaoishee](https://github.com/samiyaoishee). |
| Ramisha Hossain | Member | [@samanthahere](https://github.com/samanthahere) |
| Hrithik Dev Burman | Member | [@hrithik220](https://github.com/hrithik220) |
| Fahim Islam Farhan | Member | .[@fahimislamfarhan](https://github.com/fahimislamfarhan). |

Team name: **[bracU_dreamsnow]**

---

## AI and third-party tools disclosure

As required by Section 7.2 of the Aethermind 2026 rulebook:

| Tool | Used for |
|---|---|
| Claude (Anthropic) | Drafting and refining the pitch deck, video script and this README; research assistance |
| [ADD: AI tool, if any, used for the frontend code] | [CLAUDE CODE] |
| React, Vercel | Frontend prototype and deployment (open-source / hosting) |
| [ADD: UI libraries, icon sets, fonts] | [NOT YET] |

Any image or video made fully by AI is labelled as such. Planned tools for the build phase (TensorFlow, Keras, PostgreSQL and others) will be added to this table when they are first used.



---

## Repository structure

```
hridayu/
├── README.md
├── LICENSE
├── docs/            # pitch deck PDF, notes
└── frontend/        # static prototype (Round 1)
```

## License

Released under the [MIT License](LICENSE).

---

*Built by undergraduate students for Aethermind 2026, hosted by the BRAC University Computer Club (BUCC).*
