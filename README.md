# Crawk — Unstructured Recruiting Text → Structured JSON

<div align="center">

[![Live Demo](https://img.shields.io/badge/Live-Demo-00C853?style=for-the-badge&logo=vercel&logoColor=white)](https://crawl.vercel.app)
![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![AI](https://img.shields.io/badge/Model-Gemini%202.5%20Flash-FF6F00?style=for-the-badge&logo=google-gemini&logoColor=white)

**Paste messy text. Get structured records instantly.**

[🚀 Open Live App](https://crawl.vercel.app) • [⚡ Quick Start](#quick-start) • [🧠 Processing Modes](#processing-modes) • [🛠️ Pipeline CLI](#pipeline-cli)

</div>

---

## ✨ Why Crawk?

Crawk converts unstructured recruiting content into clean, queryable, exportable records.

Use it for:
- interview notes
- raw job descriptions
- candidate responses
- internal hiring/team feedback

You get:
- strict JSON extraction
- session-level analytics dashboards
- CSV export
- browser UI + file-based CLI pipeline

---

## 🖼️ Visual Preview

<p align="center">
  <img src="./src/assets/hero.png" alt="Crawk interface preview" width="900" />
</p>

---

## 🔴 Live Experience

- **Live app:** https://crawl.vercel.app
- **No local setup needed to try it**

> Tip: Start with one of the built-in example chips in the Analyze tab to see immediate output.

---

<a id="processing-modes"></a>
## 🧠 Processing Modes

| Mode | What it extracts |
|---|---|
| **Interview Notes** | Recommendation tier, confidence, dimension scores, strengths/concerns, summary reasoning |
| **Job Description** | Job metadata, seniority, remote policy, skills, responsibilities, compensation fields |
| **Candidate Response** | Response quality, experience level, claimed skills, flags, follow-up questions |
| **Internal Feedback** | Sentiment, urgency, category, key points, action items, risks/positive signals |

---

## 🏗️ Architecture (at a glance)

```mermaid
flowchart LR
  A[Raw text input] --> B[UI Analyze tab or CLI pipeline]
  B --> C[Gemini 2.5 Flash extraction]
  C --> D[Validated structured JSON records]
  D --> E[Dashboard charts + session insights]
  D --> F[CSV/JSON export]
```

---

<a id="quick-start"></a>
## ⚡ Quick Start

### 1) Clone + install

```bash
git clone <repository_url>
cd crawk
npm install
```

### 2) Configure environment

Create a `.env` file in the project root:

```env
VITE_GEMINI_API_KEY=your_gemini_api_key_here
```

### 3) Run locally

```bash
npm run dev
```

Open the local URL shown by Vite (usually `http://localhost:5173`).

---

<a id="pipeline-cli"></a>
## 🛠️ Pipeline CLI

Crawk also ships with a file-based pipeline for batch processing.

### Run pipeline

```bash
npm run pipeline
```

### Run without API calls (mock mode)

```bash
npm run pipeline:mock
```

### Process one file

```bash
node pipeline/run.mjs --file pipeline/inbox/your_file.txt
```

### Optional type override

```bash
node pipeline/run.mjs --file pipeline/inbox/your_file.txt --type job_description
```

---

## 📁 Input & Output Conventions

### Input naming (auto-detection)

- `jd_*.txt` → `job_description`
- `candidate_*.txt` → `candidate_response`
- `feedback_*.txt` → `internal_feedback`
- `interview_*.txt` (or default) → `interview_notes`

### Output files (`pipeline/output/`)

- `results_latest.json` (all records)
- `results_<timestamp>.json`
- type-specific CSV exports, e.g.:
  - `interview_notes_latest.csv`
  - `job_descriptions_latest.csv`
  - `candidate_responses_latest.csv`
  - `internal_feedback_latest.csv`

---

## 📜 Scripts

| Script | Purpose |
|---|---|
| `npm run dev` | Start local dev server |
| `npm run build` | Create production build |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint |
| `npm run pipeline` | Run real extraction pipeline |
| `npm run pipeline:mock` | Run mock extraction pipeline |

---

## 🔐 Environment Variables

| Variable | Required | Used by |
|---|---|---|
| `VITE_GEMINI_API_KEY` | Yes (for real extraction) | UI + pipeline |
| `VITE_ANTHROPIC_API_KEY` | No | Compatibility fallback read only by the pipeline script (UI does not use it) |

---

## 🧪 Troubleshooting

<details>
<summary><strong>"GEMINI API Key is missing"</strong></summary>

Add `VITE_GEMINI_API_KEY` to your `.env` and restart the dev server.

</details>

<details>
<summary><strong>Pipeline runs but outputs mock-style records</strong></summary>

You likely ran with `--mock` (or `npm run pipeline:mock`). Use `npm run pipeline` for real model extraction.

</details>

<details>
<summary><strong>Build works but lint fails</strong></summary>

There are existing lint issues in source files unrelated to README/docs changes.

</details>

---

## 🧭 Product Philosophy

Crawk is intentionally direct: minimal UI friction, fast extraction loops, and analytics that are easy to act on during active hiring cycles.

---

## 🤝 Contributing

PRs are welcome. Focus on:
- extraction quality
- better analytics views
- improved batch workflows
- UI/UX clarity

---

## ⭐ If this helps you

Give the repo a star and share it with teams that work with messy recruiting text.
