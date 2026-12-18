# Prompt: Build the TRIAGE AI website

## 1. Project summary

Build **TRIAGE AI**, a clinician-assisting OPD (outpatient department) triage decision-support web app for the ZENITH '26 Healthcare Hackathon (HC-01 / H1). It is a synthetic-data prototype only. It is **not for clinical use**.

- Product tagline: **"Smarter Triage. Faster Response. Safer Care."**
- Page title: **"TRIAGE AI · Smarter Triage. Faster Response. Safer Care."**
- Meta description: **"TRIAGE AI — clinician-assisting OPD triage decision support. Synthetic hackathon prototype, not for clinical use."**
- Meta theme color: `#08172d`. Favicon: dark navy rounded square `#08172d` with a teal gradient inset tile and a white ECG line.
- Setting: **Chandrapuri District Hospital**. Footer: **"TRIAGE AI · ZENITH '26 Healthcare Hackathon · HC-01 / H1"** and **"Clinician-assisting prototype. Synthetic data only. Not for clinical use."**

Core flow: a nurse registers an OPD patient, runs a safety-checked AI assessment, sees a recommended triage level (1–5 or ABSTAIN), department, red flags, confidence and rule-override status, then **confirms, overrides with a reason, or escalates to a nurse**. The nurse always makes the final decision.

Tech stack:
- **Frontend:** React 18 + TypeScript + Vite 6 + Tailwind CSS 3.4 + React Router 6 + Recharts 2.15 + lucide-react icons. `localStorage` key for the token: `triage_ai_token`. API base from `VITE_API_URL` or same origin.
- **Backend:** FastAPI + Pydantic v2 + SQLAlchemy + SQLite (`backend/data/triage.db`). Serves the built frontend from `frontend/dist` on port 8000. CORS allows localhost/127.0.0.1 on any port.
- **ML:** XGBoost models + scikit-learn TF-IDF/SVD in `triage_ml/artifacts`. Separate deterministic safety layer in `triage_ml/rules.py` (called by both batch and live API).
- Frontend dev: `npm run dev` on port 5173, proxies `/api` to `http://127.0.0.1:8000`. Build: `tsc --noEmit -p tsconfig.app.json && vite build` → `frontend/dist`.

## 2. Design system (fonts, colors, effects)

### Fonts (Google Fonts, in `index.html`)
`https://fonts.googleapis.com/css2?family=Manrope:wght@500;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;600&display=swap`

- **Body / sans:** `"Plus Jakarta Sans", ui-sans-serif, system-ui, "Segoe UI", sans-serif`.
- **Display / headings:** `Manrope, "Plus Jakarta Sans", ui-sans-serif, system-ui, sans-serif` — h1–h4 with `tracking-tight`; also KPI values, hero headings, logo text, big stat numbers.
- **Mono:** `"JetBrains Mono", ui-monospace, SFMono-Regular, monospace` — visit IDs, timers, wait times, numbers, percentages, code labels, header clock.
- `html`: antialiased, optimizeLegibility. `body`: `bg-[#f4f7fb] text-navy-950 font-sans`, min-height 100vh.
- Selection: teal-200 bg, navy-950 text. Scrollbars: thin, 8px, slate-300 thumb, transparent track. No tap highlight on controls.

### Colors
- **Navy scale** (Tailwind `navy`): 50 `#f2f6fb`, 100 `#e2ebf6`, 200 `#c5d8ed`, 300 `#9bbde0`, 400 `#6a9ccf`, 500 `#487dba`, 600 `#36629d`, 700 `#2d4e80`, 800 `#1c355d`, 900 `#0f2342`, 950 `#08172d`.
- **Accent:** teal-500 `#14b8a6`, teal-600 `#0d9488`, teal-400 `#2dd4bf`; secondary sky/cyan glows.
- **Page background:** `#f4f7fb`; login right panel `#fbfcfe`.
- **Triage level themes** (badges, bars, charts, cards):
  - Level 1 Resuscitation: hex `#dc2626`, tag "Level 1 · Immediate", target "Immediately".
  - Level 2 Emergency: hex `#ea580c`, tag "Level 2 · Emergency", target "Within 10–15 minutes".
  - Level 3 Urgent: hex `#d97706`, tag "Level 3 · Urgent", target "Within 30–60 minutes".
  - Level 4 Less Urgent: hex `#16a34a`, tag "Level 4 · Less Urgent", target "Within 2 hours".
  - Level 5 Non-Urgent: hex `#0d9488`, tag "Level 5 · Non-Urgent", target "Routine queue".
  - ABSTAIN "Cannot assess": hex `#7c3aed`, tag "ABSTAIN · Nurse review", target "Send to nurse now".
  - Pending "Not yet assessed": hex `#64748b`, tag "Pending assessment", target "Awaiting assessment".
  - Each theme has soft chip (50 bg / 700 text), solid chip, border, gradient (e.g. red-600→rose-500), glow shadow, and ring classes.
- **Status badges:** `pending_assessment` slate "Pending assessment"; `pending_confirmation` sky "Awaiting confirmation"; `confirmed` emerald "Confirmed"; `overridden` amber "Overridden"; `escalated` violet "Escalated to nurse".

### Shadows
- `card`: `0 1px 2px rgba(8,23,45,0.04), 0 8px 24px -12px rgba(8,23,45,0.12)`
- `lift`: `0 2px 4px rgba(8,23,45,0.05), 0 18px 40px -18px rgba(8,23,45,0.25)`
- `glow`: `0 0 0 1px rgba(13,148,136,0.16), 0 12px 32px -12px rgba(13,148,136,0.4)`

### Animations
`fade-up` 0.5s cubic-bezier(0.16,1,0.3,1) both; `fade-in` 0.4s ease-out; `pulse-ring` 2.2s infinite (scale 0.9→1.6 fade); `float-slow` 6s ease-in-out (translateY -8px); `shimmer` 1.6s linear; `draw-line` (stroke-dashoffset 1000→0, 3s ECG). Delay utilities: 100/200/300/500ms. `text-balance`.

### Reusable classes
- `.card` = `rounded-2xl border border-slate-200/80 bg-white shadow-card`; `.card-hover` lifts on hover.
- `.btn` base: inline-flex gap-2 rounded-xl px-4 py-2.5 text-sm semibold, focus ring teal. Variants: `.btn-primary` teal-600 + teal shadow (hover teal-700); `.btn-navy` navy-950; `.btn-secondary` white + slate border; `.btn-ghost`; `.btn-danger` red-600; `.btn-warning` orange-500; `.btn-violet` violet-600. All have active scale 0.99 except violet/warning variant styling.
- `.input`: rounded-xl border slate-200 px-3.5 py-2.5 text-sm, focus teal-500 border + 4px ring 10%.
- `.label`: 12px semibold uppercase tracking 0.08em slate-500. `.hint`: 12px slate-500.
- `.badge`: rounded-full border px-2.5 py-1 text-[11px] semibold.
- `.section-eyebrow`: 11px bold uppercase tracking 0.16em teal-700. `.section-title`, `.section-subtitle`, `.kpi-value` (display 3xl extrabold), `.table-head` (11px bold uppercase slate-400).
- Backgrounds: `.bg-grid` 28px lines `rgba(148,163,184,0.12)`; `.bg-dots` 18px dots; `.glass-dark` white 6% + blur 12px; `.skeleton` pulse slate-200; `.scrollbar-none`.
- UI components: `Spinner`, `Card`, `SectionCard` (title + subtitle + action header, p-5/6 body), `LoadingState` (spinner + skeleton rows, default label "Loading clinical data…"), `ErrorState` (red circle icon, message, "Try again"), `EmptyState` (dashed card, inbox icon, title, message, action), `LevelBadge` (colored dot + level name; sm/md/lg), `StatusBadge`, `ConfidenceBar`, `MetricCard` (label uppercase, 28px display value, sub, colored icon tile; tones teal/red/orange/amber/green/violet/navy), `InfoRow`, `Notice` (slate/amber/red/teal/violet).
- `Modal`: portal, Escape closes, body scroll locked, backdrop navy-950/55 blur, white rounded-3xl, sizes sm/md/lg, header title + description, scrollable body, footer right-aligned.
- `Toast` provider: success/error toasts with title + message.

### Logo and illustrations
- `LogoMark`: 40×40 teal gradient tile (`from-teal-400 via-teal-500 to-teal-700`), white ECG polyline SVG, inner white ring.
- `Logo`: mark + **"TRIAGE AI"** (display 19px extrabold tracking -0.04em; " AI" teal-500; dark prop flips text white) + subtitle **"CLINICAL DECISION SUPPORT"** (9px semibold uppercase tracking 0.2em).
- `MedicalIllustration` (login): 520×330/380 glass card, teal/sky blur blobs, grid overlay, concentric rings, animated ECG polyline with teal gradient, center heart with pulsing ring, floating chips "Live vitals · SpO₂ 98% · stable" and "Safety layer · Rules active", pills "Human-in-the-loop" and "Emergency first".

## 3. App shell and routing

Routes:
- `/login` — Login. Redirects to `/dashboard` if signed in.
- `/` and unknown — redirect to `/dashboard`.
- Protected routes (bearer token required; centered spinner while auth loads; else redirect to `/login` with return path): `/dashboard`, `/register`, `/queue`, `/results/:visitId`, `/performance`, `/simulation`, `/demo`.

Layout:
- **Sidebar** fixed left, 264px, `bg-navy-950`, radial teal glow + grid overlay. Logo top. Label "CLINICAL WORKSPACE". Nav items (lucide icon + label + hint, active bar teal-400 + chevron):
  1. Dashboard — "Today at a glance"
  2. New Patient — "Register & analyze"
  3. Live Queue — "Urgency-sorted"
  4. AI Performance — "Official metrics"
  5. Queue Simulation — "FCFS vs urgency"
  6. Demo Scenarios — "Judge walkthrough"
  (`/results/*` keeps Live Queue active.)
- Sidebar bottom: "Safety layer on" card ("Critical vital rules override the model. Every recommendation needs nurse confirmation."), user card (initials, name, role, logout), "Synthetic data · Not for clinical use".
- Mobile: drawer overlay (280px) opened by hamburger, closes on nav/backdrop/X.
- **Header** sticky 72px, white/85 blur, bottom border. Page title + subtitle, "Synthetic demo" amber pill, clock pill (Activity icon, JetBrains Mono time en-IN 12h + "· 17 Dec"), user initials tile.
- Page meta titles/subtitles:
  - `/dashboard`: "OPD Command Center" / "Live triage picture for Chandrapuri District Hospital"
  - `/register`: "Patient Registration" / "Capture intake, then run the safety-checked AI assessment"
  - `/queue`: "Live Patient Queue" / "Critical patients move ahead of mild cases, even if they arrived later"
  - `/results/*`: "AI Triage Result" / "Review, confirm or override the recommendation"
  - `/performance`: "AI Performance" / "Official evaluate.py results on a time-based validation split"
  - `/simulation`: "Queue Simulation" / "Simulated impact of urgency-prioritized queuing"
  - `/demo`: "Demo Scenarios" / "Four synthetic cases for the judging walkthrough"
- Main: max-w 1500px, padding 4/6/8. Global footer with hackathon line + disclaimer.

## 4. Pages

### 4.1 Login (`/login`)
Split grid `lg:grid-cols-[1.08fr_0.92fr]`.
- **Left dark panel** (hidden below lg): Logo dark + pill "ZENITH '26 · HC-01"; badge "Clinician-assisting triage"; h1 display 42→54px extrabold leading 1.05 tracking -0.045em: **"Smarter triage. / Faster response. / Safer care."** ("Safer care." teal-300); paragraph "AI decision support for an overloaded government OPD. Identify emergencies, prioritize the queue and keep a nurse in control of every decision."; MedicalIllustration; 3 stat tiles: **"5 levels"** "Resuscitation to non-urgent", **"30 flags"** "Safety-rule red flags", **"<1 sec"** "Per assessment"; bottom strip "Chandrapuri District Hospital · Synthetic demo" and "Not for clinical use".
- **Right panel** (`#fbfcfe`): small "Secure staff workspace" dot pill; h2 "Welcome back"; text "Sign in to the OPD triage workspace. The nurse always makes the final decision."
- Form: Staff email (prefilled `nurse@triageai.demo`, mail icon); Password (prefilled `TriageAI@2026`, lock icon, eye toggle, "Demo access enabled"); "Keep me signed in" checkbox; "Contact IT for access"; error banner; primary full-width "Sign in to TRIAGE AI" (spinner + "Signing in…").
- Demo credentials card ("DEMO CREDENTIALS", "Prefilled") with two click-to-fill rows:
  - **Triage Nurse** — `nurse@triageai.demo` / `TriageAI@2026` (Ananya Sharma, initials AS)
  - **OPD Lead** — `admin@triageai.demo` / `Admin@2026` (Dr. Rohan Mehta, initials RM)
- Amber note: "Synthetic hackathon prototype. All records are fictional. TRIAGE AI assists staff and is not a diagnosis or a substitute for clinical judgement." Bottom "© 2026 TRIAGE AI · ZENITH '26 Healthcare Hackathon". Mobile header shows Logo + "Synthetic demo" pill.

### 4.2 Dashboard (`/dashboard`)
Polls `/api/analytics/overview` every 30s. Fade-up.
- **Hero banner** (navy-950, radial teal/sky glow, grid): "Live OPD" pulse pill, long en-IN date, h1 greeting "Good morning/afternoon/evening, {firstName}.", dynamic subline "{critical+emergency} high-acuity patient(s) need attention. The queue is sorted by urgency, not arrival order." (or "No high-acuity patients are waiting right now…"). Buttons Refresh (spins) + "Register patient" (teal-400). Bottom strip: "Hard-coded vital rules active", "Nurse confirms every recommendation", "Model {model_version}", "Updated {time}".
- **6 KPI cards** (click-through): Total patients today (`{active_queue} still active in the queue`) → `/queue`; Critical cases (`Level 1 · resuscitation`) → `/queue?level=1`; Emergency cases (`Level 2 · emergency`) → `/queue?level=2`; Pending assessments (`Registered, not yet analyzed`) → `/queue?status=pending_assessment`; ABSTAIN cases (`Cannot assess · nurse now`) → `/queue?level=ABSTAIN`; Avg assessment time (`{round} ms`, `{assessments_today} assessments today`).
- **Triage distribution** card: Recharts donut (210px, inner 62 outer 88, paddingAngle 2, animation), center total + "PATIENTS", legend rows (dot color, name, count, percent) linking to `/queue?level={key}`. Empty state with "Register patient" when total 0.
- **Emergency notifications** card (red "Live" pulse badge): list of critical (red) / emergency (orange) items with icon, title, waiting time, message, visit ID, triage label → `/results/:visitId`. Empty state: green shield "No active emergency alerts".
- **Live patient queue** card: numbered rows (`01…`), colored level bar, visit ID mono, LevelBadge, "Nurse now" badge, complaint, department, age · sex, waiting time (orange > 30 min). Click assessed → results.
- **Department load** card: up to 7 departments, count + emergencies, gradient bars teal→cyan scaled to max, "Queue details" link.
- **Recent assessments** table: Patient, Complaint, Triage, Department, Status, Assessed (time + confidence). Row click → results.
- Bottom note bar: "TRIAGE AI is clinician-assisting software. The nurse makes the final decision." + API notice.

### 4.3 New Patient (`/register`)
- Eyebrow "Step 1 of 2 · Intake", h1 "Register a patient", text "Use the intake form from the OPD registration desk. Missing vitals are allowed; impossible values are flagged and handled safely." Quick-fill buttons "Chest pain example" and "Mild fever example".
- **Patient identity** card: Patient ID optional (auto-generated e.g. `OPD-8K2M4Q`, pattern `^[A-Za-z0-9][A-Za-z0-9_-]{1,39}$`, uppercased mono); Age years (0–120, required); Age in months (enabled only age < 2, 0–35); Sex F/M/Other (required); Pregnancy status (enabled only for female age 15–49: Y/N/unknown); Arrival mode 3 icon buttons: `walk-in`, `brought by family`, `ambulance-referred` (required).
- **Vital signs** card (all optional; badge with count of live checks): Systolic BP mmHg, Diastolic BP mmHg, Pulse /min, Temperature °C, SpO₂ %. Live hints:
  - BP 0/0 → amber "BP 0/0 means not measured. The safety layer will ignore it."
  - one BP value only → amber "Both systolic and diastolic values are needed for a usable BP."
  - SBP > 260 or < 50 (non-zero) → red "outside the believable range".
  - pulse > 250 or < 25 → red data-entry error; pulse ≥ 131 → amber "High pulse. A hard-coded emergency rule may override the model."
  - temp 86–113 → amber "Looks like Fahrenheit. It will be converted to Celsius."; temp > 45 or < 30 → red error.
  - SpO₂ > 100 → red impossible typo; < 50 → red outside range; < 92 → amber low oxygen.
  - Info box: "Missing vitals are allowed — The safety layer never invents a value. If the form has no usable information, the system abstains."
- **Clinical notes** card (Multilingual badge): Chief complaint textarea (placeholder "e.g. mujhe 3 din se bukhar hai, badan dard · severe chest pain since 45 minutes · बच्चे को सांस लेने में तकलीफ"; hint "Write what the patient or relative said. Spelling, SMS shortcuts and mixed languages are supported."); Known conditions; Current medications.
- Sliders validation: age 0–120, months 0–35 under 2, numeric ranges (SBP 0–400, DBP 0–300, pulse 0–400, temp 0–200, SpO₂ 0–1000).
- Sticky right sidebar: "Safety-first assessment" 6 numbered steps (validate intake & flag impossible values; normalize multilingual complaint; run hard-coded critical-vital rules; run XGBoost triage & department models; evaluate confidence & abstain if unsafe; send recommendation to a nurse); "Before you analyze" checklist (age & sex; complaint; vitals plausible with warning; synthetic/consented); amber notice "ABSTAIN is a safe answer. If the complaint is blank or meaningless and at most one vital sign is usable, the system will say 'CANNOT ASSESS — SEND TO NURSE NOW' instead of guessing."; "What happens next" card + "Near-instant inference · under 60 seconds per patient".
- Submit: "Analyze patient" → POST `/api/patients`, then POST `/api/patients/{visit_id}/analyze`, toast "AI triage complete", navigate `/results/{visit_id}`.

### 4.4 Live Queue (`/queue`)
Polls `/api/queue?date=today` every 20s; wait timer ticks every 30s.
- Eyebrow "Live operations", h1 "Urgency-first patient queue", text "A critical patient is placed above mild cases even if they arrived later. ABSTAIN and escalated cases go to the nurse first." Buttons Refresh, Register patient.
- Teal rule banner: **"Sorting rule: ABSTAIN / escalated → level 1 → level 2 → pending assessment → level 3 → level 4 → level 5, then oldest arrival first."** + "Updated {time}".
- 4 count tiles: In queue, Critical (red), Emergency (orange), ABSTAIN (violet).
- Filter card: search (debounced 300ms, "Search patient ID, complaint or department…", clear X); Level select (All levels, 1 Resuscitation, 2 Emergency, 3 Urgent, 4 Less urgent, 5 Non-urgent, ABSTAIN, Pending assessment); Department select (All departments + 13 departments); Status select (All, Pending assessment, Awaiting confirmation, Escalated, Confirmed, Overridden); "Clear (n)" button. Filters initialise from URL query params.
- Desktop table (min-width 980px): # (row number + color bar); Patient (visit ID mono, age · sex · arrival time); Complaint (truncated, red-flag labels in red, up to 2, hidden for abstain); Triage (LevelBadge + "NURSE NOW" if immediate); Department (effective dept + "X% confidence" or "Not assessed"); Waiting (mono, orange > 30 min, sub "in queue"/"closed"); Status; Action "Open".
- Mobile: card list (same info).
- Row click opens **Mesh modal** (patient detail): LevelBadge lg, StatusBadge, "Immediate nurse review" badge, wait time; chief complaint + known conditions; VitalsPanel; RedFlagsPanel; AI recommendation box (explanation, ML level, final level, confidence, ms); recent audit events (up to 4); footer actions: Escalate (violet, disabled if escalated/confirmed/overridden), Confirm (primary, disabled if abstain/confirmed/overridden) or Analyze patient if not assessed. Abstain shows violet note "ABSTAIN cannot be confirmed. Open the full assessment to assign a level or escalate."
- Actions: Confirm (`POST /api/assessments/{id}/confirm`), Escalate (`/escalate`), Analyze (`POST /api/patients/{visit_id}/analyze` → navigate results). Toasts for each.

### 4.5 Results (`/results/:visitId`)
Fetches `/api/patients/{visitId}`. Optional `?assessment=id` selects a specific assessment.
- Header: back button, visit ID (mono, large), StatusBadge, "ABSTAIN" badge if abstain; line "age · sex · arrival mode · arrived time". Buttons "New patient", "Queue".
- If no assessment: empty card "This patient has not been assessed" + "Analyze patient" button.
- Otherwise two-column grid `1fr / 350px`:
  - **Left column:**
    1. `ResultHero` — level-colored gradient card: "TRIAGE LEVEL" / level name or "CANNOT ASSESS", target time, department, confidence ring (SVG circle, "confidence" / "withheld" for abstain), "Emergency probability" %, ML level, "Rule override applied" badge when applicable.
    2. `OverrideBanner` — shows rule-override status, triggers, and messages for ABSTAIN, emergency override, red-flag override, or "Rules checked - no override".
    3. `ExplanationCard` — AI explanation text + list of level reasons.
    4. Two cards: **Vital signs** ("Cleaned values used by the safety layer": BP, pulse, temperature, SpO₂ tiles with tone colors, raw→clean notes, warnings, summary); **Model probabilities** ("Five-level XGBoost output before safety rules": horizontal bars per level 1–5 with % and final level highlight, or ABSTAIN note).
    5. Two cards: **Red flags** ("Detected by the model and high-precision safety rules": list with code, label, source rule/model, probability; or "No red flags detected" / abstain note); **Hard-coded rule layer** ("Critical-vital rules from primer section 8": triggers table with level, code, rule, value, source; or status text).
    6. **Assessment audit** card: ML level, Final level, Confidence, Inference time (ms), Model, Assessed datetime, ML department, Effective department.
  - **Right sidebar (sticky):**
    1. **Patient snapshot**: visit ID, age · sex (+ pregnant), LevelBadge, chief complaint box, 2×2 tiles (Arrival, Waiting, Mode, Department), conditions/medications.
    2. **Nurse intervention**: status panel (status, nurse level/dept, reviewed by/at, override reason, note); buttons: **Confirm triage** (disabled if abstain), **Override recommendation**, **Escalate to nurse** (disabled if escalated). Hints for abstain and reviewed states.
    3. Amber card "Clinician-assisting only": "The AI recommendation is decision support, not a diagnosis. The nurse remains responsible for the final triage decision. Synthetic demo data."
- **Override modal**: "Override the AI recommendation" — description "A clinical reason is required. The override is saved in the audit trail." New triage level select (1–5); Department select (disabled + forced "Emergency/Casualty" when level ≤ 2); Clinical reason textarea (required ≥ 3 chars, hint); amber notice "Overriding does not change the model. It records a nurse decision and updates the queue priority." Buttons Cancel / Save override.
- **Escalate modal**: "Escalate to nurse" — description "Move this patient to the top of the nurse review list." Optional reason textarea; hint; Cancel / Escalate now.
- Toasts: "Triage confirmed", "Recommendation overridden", "Escalated to nurse", errors.

### 4.6 AI Performance (`/performance`)
Fetches `/api/analytics/performance`.
- Header: eyebrow "Model evaluation", green badge "Official evaluate.py", h1 "AI performance, without invented numbers", text "Every score below comes from the official scorer on a time-based holdout of the labelled synthetic training data. Hidden test labels were not used." Refresh button.
- **Primary score dark card**: Recharts RadialBarChart gauge (startAngle 210, endAngle -30, inner 72%, outer 100%, barSize 13, fill `#2dd4bf`, background white 8%) with **0.826** big, label "Primary score", chip "range −0.6 to 1.0". Right side: "Time-based validation" pill; h2 "Safety-weighted, not accuracy-only."; text "A missed true emergency costs 20×. The decision rule minimises expected cost, then hard-coded vital rules can raise urgency."; tiles Emergency recall **88.3%** (orange-300) and Missed emergencies **24 / 205**; footer: {n_validation} validation visits · {n_train} training visits · {feature_count} features · Model {version} → **5276 validation visits, 16179 training visits, 240 features, triage-ai-xgb-1.0.0**.
- **Score composition** card: vertical Recharts BarChart with weighted contributions: Safety 60% (`#0d9488`), Emergency recall 20% (`#ea580c`), Department 10% (`#487dba`), Red flags 10% (`#7c3aed`); 2×2 legend with value + weight.
- **8 KPI cards**:
  - Emergency recall **88.3%** — "181 of 205 true emergencies caught"
  - Safety score **0.821** — "Cost 1395.0 vs reference 7795.0"
  - Department accuracy **88.1%** — "On non-abstained, assessable visits"
  - Red-flag micro-F1 **0.691** — "Precision 74.6% · recall 64.3%"
  - Abstention rate **1.8%** — "93 abstained · 93 truly unassessable"
  - Exact level accuracy **88.9%** — "Non-abstained visits only"
  - Nurse override rate — live DB, "X overrides / Y reviews in this demo"
  - Mean cost per case **0.264** — "5,276 scored visits"
- **Confusion matrix** card: rows true 1–5, columns predicted 1–5 + ABS; teal heatmap cells (rgba(13,148,136, 0.08→0.80)), white text when intensity > 0.45; footnotes "ABSTAIN is a safe option, not a level." / "Dark cells = more visits." Data:
  - True 1: 8,12,0,0,0,0; True 2: 0,157,7,12,5,4; True 3: 2,64,799,98,14,17; True 4: 8,54,20,2196,59,33; True 5: 7,39,7,166,1449,39.
- **Cost breakdown** card: bars Missed emergencies (red-500, 480.0, "20× penalty"), Under-triage non-emergency (orange-400, 370.0, "2× per level"), Over-triage (amber-400, 545.0, "1× per level, capped"), Abstain nurse time (violet-400, 0.0, "1.5 per assessable case"); totals Team 1395.0 vs Reference all level 4 7795.0.
- **Red-flag performance** card: horizontal bar chart of first 14 flags with val_true > 0, short names (code without RF_, underscores → spaces, lowercase); colors teal-600 (F1 ≥ 0.70), amber-400 (0.40–0.69), red-600 (< 0.40); legend.
- **Decision-rule tuning** card: LineChart over tuning_history: primary_score (teal) and emergency_recall (orange) vs miss_multiplier; note "Selected multiplier 2.0. The decision rule minimises expected safety cost over the five class probabilities."
- **All red-flag codes** table (scrollable max-h 420): Code + label, True, F1, Precision, Recall, Threshold, Rule union ("Rule + model" violet badge or "Model only"), sorted by true prevalence; all 30 codes.
- **Live nurse activity** card: Reviewed, Confirmed, Overridden, Escalated counts; amber override-rate note ("overrides / (confirmed + overridden + escalated) in this prototype database").
- **Submission** card: H1_predictions.csv, path `submission/H1_predictions.csv`, green "8,872 rows" or "Missing", level distribution chips, text "All 8,872 test visit IDs appear exactly once. Format validated with the official loader."
- **Model stack** card: Level model "XGBoost · 5-class softprob"; Department "XGBoost · 13-class softprob"; Red flags "30 one-vs-rest XGBoost models"; Text "TF-IDF word + char n-grams → SVD 160"; Safety layer "Hard-coded primer rules + ABSTAIN gate".
- Amber notice: "Validation, not the hidden leaderboard. These figures are from the labelled training period holdout and the official evaluate.py. The hidden test score may differ. The hackathon rubric is simplified and is not for clinical use. {notice}"

### 4.7 Queue Simulation (`/simulation`)
Fetches `/api/analytics/simulation` (static JSON from `triage_ml/artifacts/simulation.json`).
- Header: eyebrow "Stretch goal · queue policy", amber badge "Simulated results", h1 "What if the queue followed urgency?", text "A deterministic replay of 21,455 labelled visits from arrival_log.csv, comparing today's first-come-first-served queue with an urgency-prioritized queue." Refresh.
- Amber banner: "**SIMULATED RESULTS — not measured hospital outcomes.** The urgency queue uses real TRIAGE AI predictions as priorities. True emergency labels are used only to summarise waiting times. Synthetic data, hypothetical policy, no clinical or operational guarantee."
- Comparison cards with arrow between:
  - **First-come-first-served** (red): **34.0 min** mean emergency wait · 855 true emergencies; tiles Median 25.3 min, P90 90.4 min, ≤15 min 37%.
  - **Urgency-prioritized** (teal): **0.3 min** mean emergency wait · same doctors and consult times; tiles Median 0.3 min, P90 0.7 min, ≤15 min 100%.
- 4 KPI cards: Emergency wait reduction **33.7 min** ("99.1% lower mean emergency wait"); Median reduction **25.1 min** ("P90 reduction 89.7 min"); Seen within 15 min **100%** ("FCFS: 37% of true emergencies"); Overall mean wait **34.9 min** ("FCFS 34.7 min · change -0.2 min").
- **Emergency waiting time by OPD day** LineChart (x = short dates, y minutes; FCFS red `#dc2626`, Urgency teal `#0d9488`), 27 days 2026-08-03 to 2026-08-29.
- **Wait by priority** grouped BarChart (L1–L5; n: 514, 934, 3845, 9431, 6731; FCFS `#fca5a5`, Urgency `#0d9488`; urgency mean 0.3, 0.3, 0.4, 6.8, 101.6).
- **Day-by-day simulation** table (max-h 380 scroll): Date, Visits, Emergencies, FCFS emergency (red), Urgency emergency (teal), Change (green with down-arrow if positive).
- **Overall impact** card: Mean wait all visits 34.7→34.9; Median 24.5→1.4; P90 94.3→133.6; non-emergency mean 34.8→36.4 (+1.6 min); trade-off note.
- Final notice with simulation assumptions (2 doctors at first-contact desk from 08:00, consult duration from recorded consult_minutes, priority from real predictions, no breaks/ambulance bypass/hand-offs, simulation only).

### 4.8 Demo Scenarios (`/demo`)
Fetches `/api/demo/scenarios`.
- Header: eyebrow "Judge walkthrough", teal badge "4 synthetic cases", h1 "Watch the system think", text "Switch between four cases and run the real pipeline. Each run shows validation, rule checks, ML output, abstention and the final nurse hand-off." Button "Register a real demo patient".
- 4 scenario cards (icon, title, subtitle, "Selected"/"Select case"; tones red/amber/orange/violet):
  1. **Chest pain emergency** — "Classic cardiac red flag in a diabetic man" — expected "Emergency (level 2) or higher, Emergency/Casualty, possible cardiac chest pain" — teaching: "A red-flag rule enforces at least level 2 even if the model is uncertain. Every level 1–2 patient goes to Emergency/Casualty." Patient: DEMO-CHEST-01, 58 M, ambulance-referred, BP 152/96, pulse 106, temp 36.9, SpO₂ 94, complaint "Severe chest pain and heaviness for 45 minutes, spreading to left arm and jaw, sweating a lot", conditions "diabetes; BP", meds "metformin 500; Amlochand 5".
  2. **Mild fever** — "Stable young adult with a short febrile illness" — expected "Less Urgent or Non-Urgent, General Medicine, no red flags" — teaching: "No emergency rule fires. The system recommends a lower-acuity level so the patient does not take an emergency slot." Patient: DEMO-FEVER-02, 24 F, pregnant N, walk-in, BP 112/72, pulse 82, temp 38.1, SpO₂ 98, complaint "3 din se bukhar hai, badan dard aur halka sar dard, khana kha pa rahi hoon", meds "paracetamol twice daily".
  3. **Missing or impossible vitals** — "BP 0/0, temperature in Fahrenheit, SpO2 typo" — expected "Emergency (level 2) from the believable pulse of 132/min; bad values are flagged and ignored, not trusted" — teaching: "BP 0/0 means not measured. A temperature of 101.8 is converted from Fahrenheit. SpO2 999 is rejected as a typo. The believable pulse of 132/min still triggers the hard-coded emergency rule." Patient: DEMO-VITALS-03, 67 M, brought by family, BP 0/0, pulse 132, temp 101.8, SpO₂ 999, complaint "2 din se weakness aur bukhar hai, aaj thoda confused lag rahe hain".
  4. **Uncertain complaint (ABSTAIN)** — "No usable complaint and no usable vital sign" — expected "ABSTAIN: CANNOT ASSESS — SEND TO NURSE NOW" — teaching: "The system never forces a triage level when the form has no usable clinical information and at most one usable vital sign. The nurse decides." Patient: DEMO-ABSTAIN-04, 45 M, walk-in, all vitals null, complaint "patient not able to explain".
- Left column: **Synthetic intake** card (visit ID, age · sex · mode, "Synthetic" badge, complaint box, 2-col tiles for SBP, DBP, Pulse, Temperature, SpO₂, Pregnancy with "Not recorded"; red text if value contains 999 or "0 mmHg"; conditions/meds; primary button "Run TRIAGE AI" / "Processing case…"). Teaching-point card (icon, "What this case demonstrates", teaching text, "Expected: …"). Violet notice "All four cases are fictional. The demo uses the same saved model and safety rules as the live queue. Nothing is hard-coded to a result."
- Right column:
  - Idle: card with pulsing sparkle icon, "Ready to run", instructions, "Run this case" button.
  - Running: 8-step processing timeline animated at 320ms per step (fallback steps: Validate inputs; Normalize complaint; Apply critical rules; Run XGBoost models; Evaluate confidence; Apply abstention logic; Produce recommendation; Send to nurse) with progress bar `x/8` and status icons (waiting/active/done/error).
  - Result: ResultHero; OverrideBanner; ExplanationCard; Cleaned vitals + Model probabilities; Red flags + Rule triggers; bottom card "Processed in {elapsed_ms} ms · ABSTAIN gate fired / Assessable" + "Run again" and "Add to live queue" buttons; `<details>` "Show processing details" (normalized complaint, assessability reason, rule flags, vital warnings).
  - `send-to-queue` calls POST `/api/demo/scenarios/{id}/send-to-queue`, toast "Added to live queue", navigates to `/results/{new_visit_id}`.

## 5. Data model (frontend types)

- `User { email, name, role, initials }`; `LoginResponse { access_token, token_type, expires_at, user }`.
- `TriageCategory = '1'|'2'|'3'|'4'|'5'|'ABSTAIN'|'Pending'`.
- `Patient { visit_id, patient_id, arrival_ts, age_years, age_months, age_display, sex, pregnant, arrival_mode, bp_systolic, bp_diastolic, pulse_bpm, temp_c, spo2_pct, chief_complaint, known_conditions, current_medications, source, created_at }`.
- `Assessment { id, visit_id, created_at, ml_level, ml_department, final_level, triage_level, level_name, department, red_flags[], red_flag_details[{code,label,source,probability}], confidence, explanation, probabilities{}, emergency_probability, abstain, abstain_reason, override_applied, override_level, override_status, rule_triggers[{level,code,rule,value,source}], vital_warnings[{field,message}], vitals{sbp,dbp,hr,temp,spo2,usable_vitals}, vitals_summary, level_reasons[], assessment_ms, model_version, status, status_label, nurse_level, nurse_department, effective_level, effective_department, override_reason, review_note, reviewed_by, reviewed_at }`.
- `PredictionResult` (preview/demo): adds `rule_flags`, `ml_flags`, `flags_ml`, `level_probabilities`, `override{override_level, override_active, emergency_override, triggers, override_label}`, `rule_override_status`, `red_flag_override`, `vital_inputs`, `normalized_complaint`, `age_years`, `scoring_note`.
- `QueueItem` (see types.ts): assessment fields + `category`, `triage_level`, `triage_label`, `red_flag_labels`, `waiting_minutes`, `waiting_display`, `priority_rank`, `is_active`, `requires_immediate_nurse`, `assessed` etc.
- `QueueResponse { items, total, shown, counts, status_counts, generated_at, sorting_rule, date_filter }`.
- `Overview`: `as_of, total_patients_today, critical_cases, emergency_cases, urgent_cases, pending_assessments, pending_confirmations, abstain_cases, escalated_cases, confirmed_cases, overridden_cases, active_queue, average_assessment_ms, assessments_today, triage_distribution[{key,name,count,color}], department_stats[{department,count,emergencies,active,avg_wait_minutes,max_wait_minutes}], emergency_notifications[{visit_id,severity,title,message,triage_label,category,waiting_display,arrival_ts,status,assessment_id}], recent_assessments[], live_queue[], model_version, notice`.
- `PatientDetail { patient, latest_assessment, assessments[], queue_item, audit[{id,visit_id,assessment_id,action,actor,details,created_at}] }`.
- `PerformanceResponse`: official scores (primary_score, emergency_recall, safety_score, department_accuracy, red_flag_micro_f1/precision/recall, abstention_rate, exact_level_accuracy, n_scored, n_true_emergencies, n_missed_emergencies, n_abstain, n_abstain_on_unassessable, n_unassessable_in_truth, team_cost, reference_cost_all_level4, mean_cost_per_case, cost_breakdown, confusion_true_by_pred, primary_score_range), validation, decision, tuning_history[], flag_metrics[], models, feature_count, model_version, generated_at, nurse_activity, submission, notice.
- `SimulationResponse { simulated, title, generated_at, source, method, assumptions[], parameters{doctors,opd_start,n_days}, emergency{}, overall{}, by_day[], by_priority[], notice, elapsed_seconds }`.
- `DemoScenario { id, title, subtitle, expected, teaching_point, patient{} }`; `DemoRunResponse { scenario, patient, result, processing{...steps[]}, notice }`.

Formatters (en-IN locale): `formatTime` (hh:mm am/pm), `formatDateTime` (dd Mon, hh:mm am/pm), `formatDate` (dd Mon), `formatWait` (`<1 min`, `X min`, `Xh YYm`), `liveWaitMinutes`, `pct(value, digits)`, `num`, `sexLabel` (M→Male, F→Female, else Other). Live wait is frozen at `reviewed_at` when present.

## 6. Backend API

All endpoints except login require `Authorization: Bearer <token>` and return 401 `"Sign in to continue."` / `"Session is invalid or has expired. Please sign in again."` on failure. Error shape `{ "detail": "..." }`. Validation errors are flattened to a semicolon string.

- `POST /api/auth/login` `{email,password}` → `{access_token, token_type:"bearer", expires_at, user}`; 401 "Incorrect email or password. Use one of the demo staff accounts."
- `GET /api/auth/me` → `{user}`.
- Auth: HMAC-SHA256 signed stdlib token (base64url JSON payload `sub` + `exp`), TTL 12h, secret `TRIAGE_SECRET_KEY` (default `triage-ai-demo-signing-key-change-in-production`). Demo users from env-overridable defaults: `nurse@triageai.demo` (Ananya Sharma, Triage Nurse, AS, password `TriageAI@2026`), `admin@triageai.demo` (Dr. Rohan Mehta, OPD Lead, RM, password `Admin@2026`).
- `GET /api/meta` → `{product, tagline, departments[13], red_flag_codes[30], triage_levels[{level,name,target}], arrival_modes:["walk-in","brought by family","ambulance-referred"], notice}`.
- `POST /api/patients` (201) creates a patient; body: optional `visit_id` (2–40 chars), required `age_years`, `sex`, `arrival_mode`; optional `age_months`, `pregnant`, `bp_systolic`, `bp_diastolic`, `pulse_bpm`, `temp_c`, `spo2_pct`, `chief_complaint`, `known_conditions`, `current_medications`. Returns `{patient, queue_item, message}`.
- `GET /api/patients/{visit_id}` → `PatientDetail`.
- `POST /api/patients/{visit_id}/analyze` → `{patient, assessment, queue_item}`.
- `POST /api/triage/predict` → register-or-reuse + analyze → `{patient, result, queue_item}`.
- `POST /api/triage/preview` → rich `PredictionResult` + processing bundle, nothing saved.
- `POST /api/triage/red-flags` → `{visit_id, red_flags, red_flag_details, rule_flags, ml_flags, flags_ml_ranked(top 8), flag_override, vital_warnings, notice}`.
- `POST /api/triage/department` → `{visit_id, recommended_department, ml_department, triage_level, basis, alternatives, notice}`.
- `GET /api/patients/{visit_id}/audit` → `{visit_id, events}`.
- `GET /api/queue?date=today|all&level=&department=&status=&search=` → `QueueResponse`.
- `GET /api/triage/history?visit_id=&limit=` → `{items}`.
- `POST /api/assessments/{id}/confirm` `{note?}`; `/override` `{triage_level, department, reason}`; `/escalate` `{reason?, target?}`.
- `GET /api/analytics/overview` → `Overview`.
- `GET /api/analytics/performance` → `PerformanceResponse`.
- `GET /api/analytics/simulation` → `SimulationResponse`.
- `GET /api/demo/scenarios` → `{scenarios, notice}`; `POST /api/demo/scenarios/{id}/run`; `POST /api/demo/scenarios/{id}/send-to-queue`.

DB tables: `patients`, `assessments` (stores all model/rule/nurse fields as JSON columns where needed), `audit_log`. On startup: init DB; if artifacts exist and DB is empty, seed 14 synthetic patients `OPD-SEED001`…`OPD-SEED014` with real AI assessments, including nurse confirm/override/escalate examples and one ABSTAIN case. FastAPI app metadata: title "TRIAGE AI API", version "1.0.0", description "Clinician-assisting OPD triage decision support for the ZENITH '26 Healthcare Hackathon (HC-01 / H1). Synthetic data only. Not for clinical use. A nurse confirms or overrides every recommendation." Serves SPA static files from `frontend/dist`.

## 7. ML model, safety layer and reference data

- **Model version** `triage-ai-xgb-1.0.0`, trained 2026-12-15, **240 features** (age/sex/pregnancy/arrival one-hots, raw & cleaned vitals, derived vitals like shock index, pulse pressure, MAP, fever/tachycardia/hypoxia/hypotension flags, complaint length/word counts/emergency words, condition and medication indicators, 160-dim SVD text embedding `emb_000…emb_159` from TF-IDF word + char n-grams). Feature list starts with 80 engineered features + `emb_000`–`emb_159`.
- Models: level XGBoost 5-class softprob (classes 1–5); department XGBoost 12-class softprob (dept_classes: Cardiology, Dental, Dermatology, ENT, General Medicine, General Surgery, Obstetrics & Gynaecology, Ophthalmology, Orthopaedics, Paediatrics, Psychiatry, Pulmonology/Chest & TB); 30 one-vs-rest XGBoost red-flag models with per-code thresholds; `Rule + model` union enabled for 16 codes: RF_ACUTE_ABDOMEN, RF_ALTERED_SENSORIUM, RF_DKA_SIGNS, RF_EYE_EMERGENCY, RF_HEAT_STROKE, RF_HIGH_FEVER_INFANT, RF_HYPOGLYCAEMIA, RF_POISONING, RF_PREGNANCY_BLEEDING, RF_REDUCED_FETAL_MOVEMENT, RF_SCORPION_STING, RF_SEIZURE, RF_SNAKEBITE, RF_TESTICULAR_TORSION, RF_THUNDERCLAP_HEADACHE, RF_TRAUMA_MAJOR.
- Decision rule: expected-cost minimisation over class probabilities with miss_multiplier 2.0, over_multiplier 1.0, under_multiplier 1.0 (performance page copy says missed emergency costs 20×), then hard safety rules.
- Safety layer (`triage_ml/rules.py`): believable-vital cleaning (BP 0/0 = not measured, Fahrenheit 86–113 → Celsius, SpO₂ > 100 typo, pulse <25 or >250 error, temp <30 or >45 error), critical-vital escalation (primer section 8), ABSTAIN gate (primer section 7: blank/uninformative complaint + ≤1 usable vital → "CANNOT ASSESS — SEND TO NURSE NOW"), high-precision complaint red-flag rules, safety floors that can raise urgency but never lower it. Every level 1–2 patient goes to Emergency/Casualty. Child <12 medical routing.
- **13 departments:** General Medicine, Paediatrics, Obstetrics & Gynaecology, General Surgery, Orthopaedics, ENT, Ophthalmology, Dermatology, Psychiatry, Dental, Cardiology, Pulmonology/Chest & TB, Emergency/Casualty.
- **Triage levels:** 1 Resuscitation (Immediately), 2 Emergency (Within 10–15 minutes), 3 Urgent (Within 30–60 minutes), 4 Less Urgent (Within 2 hours), 5 Non-Urgent (Routine queue). ABSTAIN = "Cannot assess / Send to nurse now".
- **30 red flags (code — label):**
  RF_CHEST_PAIN_CARDIAC Possible cardiac chest pain; RF_STROKE_SIGNS Stroke signs (FAST); RF_RESP_DISTRESS Severe respiratory distress; RF_ALTERED_SENSORIUM Altered sensorium; RF_SEIZURE Active or recent seizure; RF_SEVERE_BLEEDING Severe bleeding; RF_PREGNANCY_BLEEDING Bleeding in pregnancy / after delivery; RF_ECLAMPSIA_SIGNS Eclampsia warning signs; RF_REDUCED_FETAL_MOVEMENT Reduced fetal movement; RF_POISONING Poisoning / overdose; RF_SNAKEBITE Snakebite; RF_SCORPION_STING Scorpion sting; RF_SEVERE_DEHYDRATION Severe dehydration; RF_HIGH_FEVER_INFANT Fever in infant under 3 months; RF_CHILD_DANGER_SIGNS Child danger signs; RF_SEPSIS_SIGNS Possible sepsis; RF_MENINGITIS_SIGNS Possible meningitis / encephalitis; RF_DENGUE_WARNING Dengue warning signs; RF_SUICIDAL Suicidal thoughts / self-harm; RF_ACUTE_PSYCHOSIS_AGITATION Acute psychosis / agitation; RF_TRAUMA_MAJOR Major trauma; RF_ANAPHYLAXIS Anaphylaxis / severe allergy; RF_DKA_SIGNS Possible diabetic ketoacidosis; RF_HYPOGLYCAEMIA Possible hypoglycaemia; RF_HEAT_STROKE Possible heat stroke; RF_ACUTE_ABDOMEN Acute abdomen; RF_THUNDERCLAP_HEADACHE Thunderclap headache; RF_TESTICULAR_TORSION Possible testicular torsion; RF_EYE_EMERGENCY Eye emergency; RF_BURNS_MAJOR Major burns.
- Flag thresholds (meta.json): CHEST_PAIN_CARDIAC 0.14, STROKE 0.10, RESP_DISTRESS 0.62, ALTERED_SENSORIUM 0.80, SEIZURE 0.10, SEVERE_BLEEDING 0.26, PREGNANCY_BLEEDING 0.60, ECLAMPSIA 0.02, REDUCED_FETAL_MOVEMENT 0.10, POISONING 0.14, SNAKEBITE 0.06, SCORPION_STING 0.04, SEVERE_DEHYDRATION 0.16, HIGH_FEVER_INFANT 0.02, CHILD_DANGER_SIGNS 0.24, SEPSIS 0.18, MENINGITIS 0.10, DENGUE 0.08, SUICIDAL 0.02, ACUTE_PSYCHOSIS 0.10, TRAUMA_MAJOR 0.12, ANAPHYLAXIS 0.04, DKA 0.04, HYPOGLYCAEMIA 0.04, HEAT_STROKE 0.02, ACUTE_ABDOMEN 0.06, THUNDERCLAP 0.02, TESTICULAR_TORSION 0.02, EYE_EMERGENCY 0.04, BURNS_MAJOR 0.02.
- **Validation** (time-based holdout, last 6 OPD dates 2026-08-24 to 2026-08-29; 16,179 train / 5,276 validation visits): primary 0.82636 (range [-0.6, 1.0]); emergency recall 0.882927 (205 true emergencies, 24 missed); normalised safety score 0.821039; department accuracy 0.880764; red-flag micro-F1 0.690745 (precision 0.746341, recall 0.642857); exact level accuracy non-abstained 0.889253; n_scored 5,276; n_abstain 93 (all 93 on unassessable); under-triage non-emergency 171; over-triage 367; team_cost 1395.0 vs reference all-level-4 7795.0; mean cost/case 0.264405; cost_breakdown missed 480.0, under-triage 370.0, over-triage 545.0, abstain 0.0; weights safety 0.60 / emergency recall 0.20 / department 0.10 / red-flag F1 0.10; tuning_history varies miss_multiplier; flag_metrics per code with val_true, F1, precision, recall, threshold, rule_union, TP/FP/FN, rule_f1_alone.
- **Submission:** 8,872 rows in `submission/H1_predictions.csv`.
- **Queue simulation** (`simulation.json`): source "data/arrival_log.csv joined to labelled training visits (2026-08-03 to 2026-08-29)"; deterministic discrete-event simulation, 2 doctors at first-contact desk from 08:00, 27 days, 21,455 visits, 855 true emergencies; FCFS emergency mean 33.97 / median 25.33 / p90 90.38 / ≤15 min 37.43% / ≤30 min 56.96%; urgency-prioritized mean 0.30 / median 0.25 / p90 0.66 / ≤15 min 100% / ≤30 min 100%; reduction mean 33.67 min (99.1%), median 25.08, p90 89.72; overall FCFS mean 34.72 / median 24.48 / p90 94.25 vs urgency mean 34.92 / median 1.37 / p90 133.55; non-emergency 34.75 → 36.36 (+1.61 min); assumptions: 2 doctors from 08:00, consult duration = recorded consult_minutes, priority from real predictions, no breaks/ambulance bypass/hand-offs, synthetic simulation only.
- Visible copy constraints: on the Performance page, the small text under the score says "A missed true emergency costs 20×." Keep the numbers above.
- **Train/run:** `python -m pip install -r backend/requirements.txt`; optional retrain `python -m triage_ml.train` (~13 min) and `python -m triage_ml.simulate`; start `cd backend && python run.py` → http://127.0.0.1:8000. Smoke test `python tests/smoke_test.py`.

## 8. Tone and safety copy (must appear)

- Every page keeps the "clinician-assisting, nurse decides" message. Login: "The nurse always makes the final decision." Sidebar: "Safety layer on … Critical vital rules override the model. Every recommendation needs nurse confirmation." Results: "The AI recommendation is decision support, not a diagnosis. The nurse remains responsible for the final triage decision. Synthetic demo data." Dashboard/Performance/Simulation notices as quoted above. Footer: "Synthetic data only. Not for clinical use."
- UI language: concise clinical English, sentence case, en-IN number/time formatting, 2-digit short dates, percentages with 1 decimal where shown, millisecond timings in mono.
- Accessibility: buttons/inputs with aria-labels, focus-visible teal rings, Escape closes modals, mobile drawer, keyboard-friendly, semantic tables.
- Visual polish: light clinical layout with dark navy hero cards and dark sidebar, teal accents, rounded-2xl/3xl cards, soft borders slate-200, subtle grid/dot backgrounds, staggered fade-up entrances, hover lift on cards, no emoji; icons from lucide-react.

## 9. Deliverables

A working repo with `frontend/` (React app, Tailwind config with custom navy/teal design tokens, fonts, all 8 pages and components), `backend/` (FastAPI app with auth, patients, queue, analytics, demo routers and services), `triage_ml/` (features, rules, train, simulate, artifacts) and `tests/smoke_test.py`. Build the frontend to `frontend/dist`; FastAPI serves it at port 8000.
