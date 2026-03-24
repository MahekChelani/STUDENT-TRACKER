# Next-Gen Student Tracker Blueprint (VESIT)

This document upgrades a **basic student tracker** into a **high-impact campus intelligence platform** for students, teachers, coordinators, TPO, and alumni.

---

## 1) Product Vision

Build a **lifecycle platform** (admission → academics → activities → internships → placements → alumni) where:
- students get personalized growth guidance,
- faculty gets one-click academic + mentoring dashboards,
- departments get verified evidence for accreditation and outcomes,
- graduating students get auto-generated resume/portfolio/transcript bundles.

---

## 2) Roles & Two-Dashboard Structure (Minimum)

## A) Student Dashboard
- Profile completeness + document vault.
- Semester-wise marks + CPI/SPI trend.
- Attendance (live) with shortage alerts.
- Event/hackathon/workshop/council history.
- Internship/placement tracker.
- AI mentor recommendations (skills, projects, study plan).
- End-of-4th-year auto resume + portfolio export.

## B) Faculty/Teacher Dashboard
- Class/division quick view (D5/D10/D15/D20, A/B/C by branch).
- One-click semester result analytics for entire class.
- Attendance insights + at-risk list.
- Pending document verification queue.
- Counselling/mentoring notes.
- Internship/placement pipeline for students.
- Department reports export (NBA/NAAC-ready evidence).

### Optional additional dashboards
- HoD/Admin Dashboard (policy/config + institute-level analytics)
- TPO Dashboard (eligible students, company criteria matching)

---

## 3) Core Modules (Your existing idea + structured)

1. **Student Master Profile**
   - UID-based identity, personal/academic details.
   - Guardian/contact details, category/reservation, hostel/travel.

2. **Academic Record Engine**
   - Sem 1 to 8 marks, backlog history, revaluation flags.
   - Subject-wise analytics and improvement index.

3. **Attendance Module**
   - Division model exactly like current college flow: D5A/B/C, D10A/B/C, D15A/B/C, D20A/B/C with branch mapping (INFT, AIDS, COMPS, EXTC).
   - Excel import support + API-ready attendance capture.
   - Defaulter prediction and recovery plan suggestions.

4. **Activity & Achievement Ledger**
   - Workshops, hackathons, councils, clubs, sports, volunteering.
   - Evidence attachment + faculty approval workflow.

5. **Certificate & Document Vault**
   - Marksheet, LC, caste docs, internship letters, certificates.
   - Versioning + expiry reminders + tamper detection metadata.

6. **Internship/Placement Tracker**
   - Applications, rounds cleared, offers, CTC, joining status.
   - Eligibility engine by CPI, backlog, skills.

7. **Graduation Pack Generator**
   - Auto-generate: resume, project profile, activity transcript, verified achievement summary.

---

## 4) “Unique” Features That Make It Stand Out

## 4.1 Academic Digital Twin
Create a simulated student growth model that predicts likely performance in next semester based on attendance, marks trajectory, and engagement.
- Output: “If attendance improves by 8%, expected grade band rises by X.”
- Helps students take measurable actions.

## 4.2 Opportunity Match Score
A recommendation engine that matches students to:
- internships,
- hackathons,
- workshops,
- electives,
- mentors,
based on profile + history + goals.

## 4.3 Explainable At-Risk Alerts
Not just “at risk”, but **why**:
- low attendance in specific subjects,
- dropping internal marks,
- low engagement in practical/project components.

## 4.4 Evidence Trust Layer (Anti-Fake Certificate Flow)
- OCR extraction from uploaded certificate.
- QR/barcode parsing where available.
- issuer name/date/event normalization.
- confidence score + human verification queue.
- immutable verification log (who approved and when).

## 4.5 One-Click Division Intelligence Frame
For a selected division (e.g., D10B INFT), show in one frame:
- attendance heatmap,
- pass/fail split,
- toppers,
- backlog clusters,
- placement readiness band,
- pending document verifications.

## 4.6 Student Copilot (Gemini/OpenAI-ready)
- Weekly “what to improve next” tips.
- Personalized study + skill roadmap.
- Resume bullet point suggestions from verified records.
- Interview Q&A based on student projects.

## 4.7 Auto Improvement Loop (Project’s key differentiator)
System continuously learns from outcomes:
- Which interventions improved attendance?
- Which workshops correlate with better placement?
- Which mentorship actions helped low performers?
Then it recommends proven interventions to teachers.

## 4.8 Micro-Credential Wallet
Convert verified participation into institution-defined points/badges:
- leadership,
- technical depth,
- consistency,
- social impact.
Useful for recommendation letters and placement shortlisting.

## 4.9 Parent/Guardian Snapshot (Optional)
Limited-view monthly progress digest to improve accountability.

## 4.10 Alumni Continuity Layer
After graduation, student can still access verified transcript bundle and achievements archive via UID.

---

## 5) Automation Ideas (High ROI)

- Auto-fetch event participation from college event systems (where integration possible).
- Excel-to-database sync job for attendance legacy process.
- Placement eligibility auto-lists per company criteria.
- AI summarization of class performance for faculty meetings.
- Scheduled nudges:
  - attendance shortage warning,
  - pending document upload,
  - internship deadline alerts.

---

## 6) Data Governance & Permissions

## Access model
- **Student:** view own records, upload claims, cannot self-verify critical entries.
- **Teacher/Mentor:** verify, annotate, update academic/mentoring records.
- **TPO/Admin:** placement and institute-level controls.
- **Audit Log:** every sensitive change is time-stamped and actor-stamped.

## Security controls
- Role-based access control (RBAC).
- Sensitive document encryption at rest.
- PII masking for non-authorized views.
- Signed verification records.

---

## 7) Suggested Tech Stack (Practical)

- **Frontend:** Next.js + TypeScript + Tailwind + charts.
- **Backend:** FastAPI (Python) or Node/NestJS.
- **DB:** PostgreSQL (transactional) + Redis (cache/queues).
- **Storage:** S3-compatible object storage for documents.
- **AI Services:** Gemini API/OpenAI API for recommendations and summaries.
- **OCR/Verification:** Tesseract + OpenCV + QR parser + custom rule engine.
- **Background Jobs:** Celery/RQ (Python) or BullMQ (Node).

---

## 8) Suggested Database Entities

- students
- users (auth)
- divisions
- subjects
- attendance_records
- semester_results
- activities
- certificates
- certificate_verification_logs
- internships
- placements
- counselling_notes
- opportunities
- recommendations
- notification_logs
- audit_logs

---

## 9) UX Priorities (Critical for Demo Impact)

- Role-specific home screens (student vs teacher).
- “One-click summary” cards above deep tables.
- Traffic-light indicators (green/amber/red) for risk.
- Timeline view for each student across 4 years.
- Smart filters: branch, division, semester, risk band, placement status.

---

## 10) 90-Day Implementation Plan

## Phase 1 (Weeks 1-3): Foundation
- Auth + RBAC + student master + semester results + attendance import.

## Phase 2 (Weeks 4-6): Evidence & workflow
- Activity ledger + certificates + verification queue + audit logs.

## Phase 3 (Weeks 7-9): Insights
- Division intelligence frame + at-risk engine + notifications.

## Phase 4 (Weeks 10-12): AI + graduation outcomes
- Student copilot + opportunity matching + resume/portfolio generator.

---

## 11) Demo Script (For judges/teachers)

1. Open teacher dashboard for D10B.
2. Show one-click class intelligence with weak areas.
3. Open one student UID and show 4-year timeline.
4. Upload certificate and run trust-layer verification.
5. Show AI recommendation and generated improvement plan.
6. Generate final-year resume + verified achievement summary.

This turns the project from “simple student tracker” into a **decision support system for academic success and employability**.
