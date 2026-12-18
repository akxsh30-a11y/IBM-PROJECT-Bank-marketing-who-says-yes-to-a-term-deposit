# 🏦 Bank Marketing Campaign — Data Analysis Report

An interactive, fully self-contained data analysis report built as a single HTML file.  
It explores a Portuguese bank's telephone marketing campaign, covering data quality, distributions, correlations, KPIs, and an AI-powered Q&A assistant.

---

## 📋 Project Info

| Field | Detail |
|---|---|
| **Student** | Akash S |
| **Roll No** | 26250107 |
| **Branch** | MCA — 1st Year |
| **College** | St. Aloysius Deemed to be University, Mangalore |
| **Date** | 19 / 12 / 2026 |
| **Dataset** | bank.csv — UCI Machine Learning Repository |
| **Records** | 11,162 rows × 17 columns |
| **Target** | `deposit` — did the client subscribe to a term deposit? (yes / no) |

---

## 🗂️ Repository Structure

```
MY PROJECT/
├── bank_analysis.html   # Complete interactive report (open in any browser)
├── archive/
│   └── bank.csv         # Raw dataset (11,162 rows × 17 columns)
└── README.md            # This file
```

> **To view the report:** simply open `bank_analysis.html` in any modern browser — no server, no build step, no dependencies to install.

---

## 🔍 Dataset

**Source:** [UCI Machine Learning Repository — Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing)

The data comes from a **Portuguese bank's direct telephone marketing campaign**. The goal is to predict whether a client will subscribe to a **term deposit** (the `deposit` column).

### Columns

| Column | Type | Description |
|---|---|---|
| `age` | Numerical | Client age (18–95) |
| `job` | Categorical | Employment type (12 categories) |
| `marital` | Categorical | Marital status — married, single, divorced |
| `education` | Categorical | Education level — primary, secondary, tertiary, unknown |
| `default` | Categorical | Has credit default? yes / no |
| `balance` | Numerical | Avg yearly account balance in euros |
| `housing` | Categorical | Has housing loan? yes / no |
| `loan` | Categorical | Has personal loan? yes / no |
| `contact` | Categorical | Contact communication type — cellular, telephone, unknown |
| `day` | Numerical | Day of month of last contact (1–31) |
| `month` | Categorical | Month of last contact |
| `duration` | Numerical | Last call duration in seconds |
| `campaign` | Numerical | Number of contacts in this campaign |
| `pdays` | Numerical | Days since last prior campaign contact (−1 = never) |
| `previous` | Numerical | Contacts before this campaign |
| `poutcome` | Categorical | Outcome of previous campaign |
| `deposit` | **Target** | Subscribed to term deposit? **yes (47.4%) / no (52.6%)** |

---

## 📑 Report Sections

The report is organised into **6 sections**, all accessible from the left navigation panel.

### 0. About the Data
- Dataset overview — 11,162 records, 17 columns, 7 numerical, 9 categorical, 1 target
- Scrollable data preview table (all rows, first 7 visible)
- Full column dictionary with types and descriptions

### 1. Data Cleaning & Quality Check
- **Zero missing values** and **zero duplicates** confirmed via Python
- All 17 columns loaded with correct dtypes
- Outliers in `balance`, `duration`, and `campaign` identified and **intentionally retained** (real customer variation)
- `"unknown"` labels documented as a valid encoded category
- `pdays = −1` sentinel (never contacted) explained and retained
- Complete cleaning checklist with before/after status

### 2. Data Distribution
- **7 numerical columns** — histogram + box plot side by side, with min / Q1 / median / mean / Q3 / max stats strip
- **Categorical columns** — horizontal bar charts sorted by frequency (job, education, marital, contact, month)
- All charts rendered interactively using **ECharts 5**

### 3. Correlation Analysis
- Pearson correlation heatmap across all 7 numerical columns
- Top 4 numerical correlations with the target variable (`deposit`)
- Point-biserial correlation table with significance badges (Strong / Moderate / Weak)
- **Cramér's V** bar chart for all categorical columns vs `deposit`
- Deposit subscription rate by key features (month, poutcome, contact, housing, job, loan)

### 4. Key Performance Indicators (KPIs)
- 8 top-line KPI cards with coloured accent bars and trend badges
- **4 ECharts visualisations:**
  - Subscription donut chart (yes 47.4% / no 52.6%)
  - Conversion rate by number of contacts (diminishing returns chart)
  - Avg call duration — subscribers (537s) vs non-subscribers (220s)
  - Monthly conversion rate — colour-coded by performance tier
- 6 actionable insight cards with recommendations

### 5. AI Assist *(Groq API — bring your own key)*
- Paste your free **Groq API key** (`gsk_...`) to unlock the assistant
- Ask any question about the dataset, analysis, or KPIs in natural language
- Powered by **Llama 3.3 70B** (via Groq) with the full dataset context baked into the system prompt
- **Streaming responses** — text appears token-by-token
- Multi-turn conversation memory within the session
- Key stored in `sessionStorage` only — never sent anywhere except `api.groq.com`

---

## 📊 Key Findings

| KPI | Value |
|---|---|
| Overall subscription rate | **47.4%** |
| Avg call duration (subscribers) | **537s** vs 220s non-subscribers |
| Prior campaign success conversion | **91.3%** |
| Best performing month | **December — 90.9%** |
| Best performing job segment | **Students — 74.7%** |
| Cellular vs unknown channel | **54.3%** vs 22.6% |
| Strongest numerical predictor | `duration` (r = +0.467) |
| Strongest categorical predictor | `month` (Cramér's V = 0.306) |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Analysis | Python · pandas · numpy · scipy |
| Report | Vanilla HTML + CSS (single file, no framework) |
| Charts | [ECharts 5](https://echarts.apache.org/) (CDN) |
| AI Assistant | [Groq API](https://console.groq.com/) · Llama 3.3 70B |

No build tools, no npm, no backend. The entire report runs client-side in the browser.

---

## 🚀 Getting Started

### View the report
1. Clone or download this repository
2. Open `bank_analysis.html` in any modern browser (Chrome, Firefox, Edge, Safari)
3. That's it — all charts render immediately

### Use the AI Assistant
1. Get a free API key from [console.groq.com](https://console.groq.com/)
2. Scroll to **Section 5 — AI Assist** in the report
3. Paste your key and click **Save Key**
4. Ask any question about the analysis

---

## 📸 Sections Preview

```
Left nav                 Main content
─────────────────        ──────────────────────────────────────
📋 About the Data   →   Dataset overview, preview table, column dictionary
🧹 Data Cleaning    →   Quality checks, cleaning checklist
📊 Distribution     →   Histograms, box plots, categorical bars
🔗 Correlation      →   Heatmap, Cramér's V, deposit rate charts
📈 KPIs             →   8 KPI cards + 4 charts + 6 insights
🤖 AI Assist        →   Groq-powered Q&A with full dataset context
```

---

## 📄 License

This project is submitted as an academic assignment.  
Dataset is sourced from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/222/bank+marketing) under their terms of use.
