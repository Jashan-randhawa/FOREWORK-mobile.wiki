# ATS Resume Intelligence Studio

The **ATS (Applicant Tracking System) Resume Intelligence Engine** in FOREWORK Mobile is a proprietary, deterministic resume evaluation and keyword alignment framework. Built to simulate modern enterprise ATS parsers (Workday, Greenhouse, Lever, Taleo), the engine provides candidates and recruiters with actionable, mathematical clarity regarding candidate resume viability.

---

## 🔬 Core Engine Architecture

```
                                  ┌───────────────────────────┐
                                  │      Candidate Resume     │
                                  │ (Profile Doc / Plain Text)│
                                  └─────────────┬─────────────┘
                                                │
                                                ▼
                                  ┌───────────────────────────┐
                                  │   Target Job Description  │
                                  │ (Active Job / Custom JD)  │
                                  └─────────────┬─────────────┘
                                                │
                                                ▼
                                  ┌───────────────────────────┐
                                  │    Deterministic Engine   │
                                  │   (POST /api/ats/analyze) │
                                  └─────────────┬─────────────┘
                                                │
                 ┌──────────────────────────────┼──────────────────────────────┐
                 ▼                              ▼                              ▼
      ┌────────────────────┐         ┌────────────────────┐         ┌────────────────────┐
      │  Dual Score Gauges │         │  6-Metric Rubric   │         │  Diagnostic Views  │
      ├────────────────────┤         ├────────────────────┤         ├────────────────────┤
      │ • Parseability %   │         │ 1. Parseability 20 │         │ • Skill Gap Badges │
      │ • Job Match Fit %  │         │ 2. Alignment    30 │         │ • Formatting Risks │
      │ • Confidence Score │         │ 3. Experience   20 │         │ • Recommendations  │
      │ • Version Indicator│         │ 4. Structure    10 │         │ • "Why?" Modal     │
      │                    │         │ 5. Qualifications10│         │ • Pre-Apply Check  │
      │                    │         │ 6. Evidence     10 │         │                    │
      └────────────────────┘         └────────────────────┘         └────────────────────┘
```

---

## 📊 Dual Metric Discs (`ATSScoreGauge.tsx`)

Rather than relying on a single ambiguous score, the engine computes two distinct operational metrics:

1. **ATS Parseability Disc**:
   - Measures how accurately an automated parser can extract text, work history, contact metadata, and dates without corruption or OCR failure.
   - Evaluates typography hygiene, table structure, columns, and section headers.
2. **Job Match Fit Disc**:
   - Measures the semantic and lexical alignment between candidate skills/experience and the target job description.
   - Evaluates keyword density, hard skill matches, soft skill relevance, and role seniority.

### Deterministic Tone Tiers
| Tier | Score Range | Color Token | Meaning |
|---|---|---|---|
| **High Compatibility** | $\ge 80 / 100$ | **Emerald** (`#10B981`) | Optimized for automated screening; high pass probability. |
| **Moderate Alignment** | $60 - 79 / 100$ | **Amber** (`#F59E0B`) | Missing some preferred skills or has minor formatting warnings. |
| **High Parseability Risk**| $< 60 / 100$ | **Rose** (`#EF4444`) | Severe keyword gaps or formatting issues likely to cause rejection. |

---

## 📐 100-Point Deterministic Evaluation Rubric (`ScoreBreakdownView.tsx`)

The overall score is calculated across six mathematically weighted categories totaling 100 points:

| Rubric Dimension | Max Points | Evaluation Scope |
|---|:---:|---|
| **1. Parseability & Extraction** | **20 pts** | Clean document parsing, standard character encoding, lack of complex tables or multi-column layouts that break reading order. |
| **2. Job Alignment & Keyword Match** | **30 pts** | Exact and fuzzy matching of mandatory technologies, domain tools, and job description requirements. |
| **3. Experience Relevance** | **20 pts** | Career trajectory, seniority alignment, years of experience matching role level, and chronological progression. |
| **4. Structure & Section Standards** | **10 pts** | Standardized section headers (Experience, Education, Skills, Projects) identifiable by ATS parsers. |
| **5. Qualifications & Education** | **10 pts** | Academic credentials, industry certifications, degree requirements, and specialized licenses. |
| **6. Evidence & Measurable Impact** | **10 pts** | Presence of quantified achievements (metrics, percentages, dollars saved, users impacted) rather than passive responsibility lists. |

---

## 🎯 Modular Diagnostic Views

### 1. Categorized Skill Match Analysis (`SkillMatchView.tsx`)
- Provides interactive filter chips: `All`, `Matched`, `Missing`.
- Visual breakdown:
  - 🟢 **Matched Skills**: Confirmed skills present in both resume and vacancy.
  - 🔴 **Missing Required Skills**: Non-negotiable mandatory skills required by the employer that were missing from the candidate's resume.
  - 🟡 **Missing Preferred Skills**: Recommended bonus qualifications that could increase competitiveness.

### 2. Formatting & Layout Risk Audit (`FormattingIssuesView.tsx`)
- Detects layout anomalies that trigger ATS parser failures.
- Categorizes each detected issue by severity:
  - 🚨 `CRITICAL`: Complex tables, scanned image-only PDF, or unparseable fonts.
  - ⚠️ `HIGH`: Missing essential contact info or non-standard section headings.
  - ℹ️ `MEDIUM`: Date format inconsistencies or heavy graphic elements.
  - 💡 `NOTICE`: Minor bullet point formatting suggestions.
- Includes actionable **"How to Fix"** guidance for each detected issue.

### 3. Actionable Recommendations (`RecommendationsView.tsx`)
- Prioritized improvement advice sorted by impact potential:
  - Keyword density enhancements.
  - Action verb strengthening.
  - Quantifying impact metrics.

### 4. "Why is my score X/100?" Derivation Modal (`ATSExplanationModal.tsx`)
- Full mathematical transparency:
  - Displays the deterministic score breakdown.
  - Explains the exact scoring formula applied.
  - Reassures candidates that scoring is objective, deterministic, and free of arbitrary randomness.

### 5. Pre-Application Diagnostic Widget (`JobDetailATSCheck.tsx`)
- Directly integrated into the candidate Job Description view (`app/description/[id].tsx`).
- Allows candidates to test their resume compatibility with 1 tap **before** submitting their formal application.

---

## 🕒 Scan History & Workspace

- **Input Flexibility**:
  - *Stored Resume*: Automatically pulls the candidate's active profile resume document from MongoDB.
  - *Pasted Text*: Allows users to paste plain text snippets to test draft revisions.
  - *Target Job*: Select from live platform openings or paste any external job description.
- **Scan History (`GET /api/ats/history`)**:
  - Archives previous scans with date, score badge, and target title.
  - 1-tap re-hydration allows reviewing previous scan results without spending credits or re-running analysis.

---

## 📦 Standalone NPM Package (`@jashan-randhawa/forework-ats-engine`)

The scoring engine and UI components are published as a standalone, reusable npm package on **GitHub Packages**.

### Installation

```bash
# 1. Point @jashan-randhawa scope to GitHub Packages registry
echo "@jashan-randhawa:registry=https://npm.pkg.github.com" >> .npmrc

# 2. Install the package
npm install @jashan-randhawa/forework-ats-engine
```

### Usage: Pure Scoring Engine (Framework-Agnostic)

```ts
import { getScoreTone, METRIC_CONFIG, getSeverityStyle } from '@jashan-randhawa/forework-ats-engine';

// Classify score into visual/semantic tone
const tone = getScoreTone(85);
console.log(tone.label);       // "Strong Compatibility"
console.log(tone.badge);       // "Excellent"
console.log(tone.borderColor); // "#10B981"
```

### Usage: React Native UI Components

```tsx
import {
  ScoreDisc,
  ScoreBreakdownView,
  FormattingIssuesView,
  RecommendationsView,
} from '@jashan-randhawa/forework-ats-engine';

// Score gauge disc
<ScoreDisc score={85} title="ATS Parseability" subtitle="Strong Compatibility" />

// 6-Category Rubric breakdown
<ScoreBreakdownView
  breakdown={{ parsing: 18, job_match: 24, experience: 16, sections: 9, qualifications: 8, quality: 7 }}
/>
```

