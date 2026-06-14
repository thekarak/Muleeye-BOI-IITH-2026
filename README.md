# Muleeye-BOI-IITH-2026
An AI powered MULE Account detection and Network Intelligence system

```markdown
# 🦊 MULEEYE — AI-Powered Mule Account Detection & Network Intelligence System

**BOI x IIT Hyderabad Hackathon 2026 | Problem Statement 2**

> Closing the Gap Between Rule-Based Detection and AI-Powered Network Intelligence

[![PR-AUC](https://img.shields.io/badge/PR--AUC-0.86-blue)]()
[![Recall](https://img.shields.io/badge/Recall-0.91-success)]()
[![Precision](https://img.shields.io/badge/Precision-0.78-orange)]()
[![License](https://img.shields.io/badge/License-MIT-lightgrey)]()

---

## 📌 Overview

**MULEEYE** is an end-to-end AI/ML system for real-time detection, prediction, and prevention of **mule account networks** across UPI, IMPS, NEFT, RTGS, Cards, and Net Banking.

EDA on the BOI dataset (9,082 accounts) confirms a **0.89% mule rate** (81/9,082) — a severe class imbalance that validates our SMOTE strategy. Critically, our analysis found the existing **TMS flag (F3912, corr=0.969)** misses **2 real mule accounts** and generates **3 false positives** — the exact gap MULEEYE closes.

| Metric | Value |
|---|---|
| Dataset | 9,082 accounts |
| Raw → Cleaned Features | 3,924 → 3,016 |
| Target | F3924 (Mule=1 / Non-Mule=0) |
| Mule Rate | 0.89% (81 / 9,082) |
| PR-AUC | 0.86 |
| Recall | 0.91 |
| Precision | 0.78 |
| Final Target (post-tuning) | PR-AUC ≥0.90 \| Recall ≥92% \| Precision ≥80% |

---

## 🚨 The Problem

Mule accounts receive and rapidly disburse proceeds of cybercrime, acting as relay nodes in layered fraud networks — the primary monetisation mechanism for digital payment fraud in India.

| Metric | FY 2021–22 | FY 2023–24 |
|---|---|---|
| Fraud Cases (PSBs) | 8,752 | 32,363 (+270%) |
| Amount Involved | ₹904 Cr | ₹2,714.64 Cr |
| Mule Account Share | ~34% | 53% |
| Detection Time | 72+ hours | 72+ hours |
| **MULEEYE Target** | — | **< 10 minutes** |

### Four Critical Gaps in Current Systems
1. **Network Relay Patterns** — only graph analytics expose cross-account topology; rule-based TMS is blind to it.
2. **Cross-Channel Velocity** — fraudsters split funds across UPI/IMPS/Net Banking to evade per-channel thresholds (F527).
3. **Pre-Activation Dormancy** — dormant accounts suddenly receiving high-velocity funds (F2582).
4. **Government Alert Correlation Gap** — TMS can't cross-reference I4C cyber fraud tickets with live transactions (F3887).

---

## ✨ Six Key Differentiators

- 🧠 **Three-Layer Detection Engine** — XGBoost (α=0.60) + Isolation Forest (β=0.25) + Rule Engine (γ=0.15), grid-search optimised weighted fusion
- 🕸️ **Interactive Network Visualizer** — force-directed graph, temporal animation, risk-coloured nodes, SHAP waterfall Detective Cards
- ⏱️ **Early Warning System (EWS)** — 7-day lagged behavioural features, pre-activation signature detection, 4-tier escalation
- 🛡️ **Victim Shield** — backward BFS traversal O(V+E), 3-hop victim identification, auto protective freeze queue
- 📄 **Auto RBI STR Generator** — PMLA 2002 + RBI KYC-compliant report in **<2 seconds** (vs 3–4 hours manual)
- 📡 **Real-Time Regulatory Feed** — tri-source ingestion: cross-channel transactions + TMS alerts + I4C Govt Cyber Fraud alerts

---

## 🔍 Key EDA Findings

- **Severe Class Imbalance**: 0.89% mule rate → mandates SMOTE + PR-AUC as primary metric
- **F3912 TMS Flag Gap**: existing flag (corr=0.969) misses 2 real mules + 3 false positives
- **F670 Round-Number Pattern**: 160% higher in mules (0.235 vs 0.090) — strongest behavioural signal
- **Student Occupation Risk (F3891)**: 1.94% mule rate — 2.2× the dataset average

### Top SHAP Features (Preliminary XGBoost Run)

| Rank | Feature | Mean \|SHAP\| | Interpretation |
|---|---|---|---|
| 1 | F3912 (TMS Flag) | 0.421 | Existing TMS flag, high weight |
| 2 | F670 (Round Amount) | 0.187 | Structuring behaviour |
| 3 | F2779 (Cross-Account) | 0.164 | Relay node pattern |
| 4 | F2122 (Exit Velocity) | 0.143 | Fast fund disbursement |
| 5 | F3043 (KYC Strength) | 0.098 | Weak KYC = higher risk |
| 6 | F2582 (Dormancy Flag) | 0.089 | Pre-activation signal |
| 7 | F3887 (I4C Flag) | 0.076 | Govt cyber fraud alert |
| 8 | F2285 (Transaction Amt) | 0.071 | Large incoming amounts |
| 9 | F1692 (Graph Centrality) | 0.054 | Low isolation = relay node |
| 10 | F531 (Temporal Pattern) | 0.041 | Odd-hour activity |

---

## 🏗️ System Architecture

```
┌─────────────────────┐   ┌──────────────────────┐   ┌────────────────────┐   ┌──────────────────────┐
│  1. DATA INGESTION    │ → │ 2. FEATURE ENGINEERING│ → │ 3. DETECTION ENGINE │ → │ 4. OUTPUT & COMPLIANCE│
│  BOI DataSet.csv      │   │  Preprocessing         │   │ L1: XGBoost          │   │ Risk Dashboard        │
│  UPI/IMPS/NEFT/RTGS    │   │  Graph (NetworkX)      │   │ L2: Isolation Forest │   │ Network Visualizer    │
│  I4C / TMS alert feeds │   │  Temporal sin/cos enc. │   │ L3: Rule Engine      │   │ EWS + Victim Shield   │
│                        │   │  RFE + SHAP selection  │   │ Weighted Fusion      │   │ Auto STR PDF + API    │
└─────────────────────┘   └──────────────────────┘   └────────────────────┘   └──────────────────────┘
```

### Mule Risk Score Formula

```
Mule Risk Score = α · P(XGBoost) + β · A(IsolationForest) + γ · R(RuleEngine)

α = 0.60 | β = 0.25 | γ = 0.15  (all normalised [0,1], score 0–100)

Tiers: Low (0–40) | Elevated (41–60) | High (61–75) | Critical (76–100)
```

### Three-Layer Detection Engine

| Layer | Algorithm | Hyperparameters | Output |
|---|---|---|---|
| L1 — Primary | XGBoost | 100 estimators, max_depth=6, lr=0.05, SMOTE + scale_pos_weight, Platt scaling | Supervised P ∈ [0,1] |
| L2 — Novelty | Isolation Forest | 200 estimators, contamination=0.02, auto threshold | Unsupervised A ∈ [0,1] |
| L3 — Rules | Rule Engine | Age<30d: +0.25, ≥5 sources/3h: +0.20, Exit<2h: +0.25, Round≥70%: +0.15 | Explainable R ∈ [0,1] |

### Worked Example (Account X, F3924=1)

```
P (XGBoost)        = 0.87 → 0.60 × 0.87 = 0.522
A (IsolationForest) = 0.79 → 0.25 × 0.79 = 0.198
R (RuleEngine)      = 1.00 → 0.15 × 1.00 = 0.150
─────────────────────────────────────────────
Final Risk Score = (0.522 + 0.198 + 0.150) × 100 = 87/100 → CRITICAL → Auto STR triggered
```

---

## 🧪 Baseline Experimental Results

(9,082 accounts, stratified 80/20 train-test split)

| Model Configuration | PR-AUC | Recall | Precision |
|---|---|---|---|
| Baseline XGBoost (no SMOTE) | 0.71 | 0.61 | 0.68 |
| After SMOTE (k=5) | 0.84 | 0.88 | 0.76 |
| Isolation Forest standalone | — | — | F1 = 0.67* |
| **Weighted Ensemble (preliminary)** | **0.86** | **0.91** | **0.78** |

*Anomaly detection F1 on confirmed mule set. 5-fold CV variance: ±0.03 PR-AUC.*

✅ **Key Validation**: SMOTE closes the recall gap from 61% → 91%, validating the class-imbalance strategy.

---

## 🧰 Tech Stack

| Component | Prototype | Production |
|---|---|---|
| Frontend | React.js + Tailwind CSS | React.js + TypeScript |
| Backend | Python FastAPI | FastAPI + Celery async workers |
| ML | XGBoost + Scikit-Learn + SMOTE | XGBoost int8 quantized + Redis cache |
| Graph | NetworkX + react-force-graph-2d | Neo4j / Apache GraphX (million-node) |
| Storage | SQLite (local) | PostgreSQL + Redis (sub-50ms) |
| Deploy | Local / Streamlit demo | Docker + Kubernetes |
| Inference | < 500ms per account | < 200ms (pre-computed graph features) |

---

## 🌟 Feature Highlights

### 🕸️ Interactive Network Graph Visualizer
Force-directed graph (`react-force-graph-2d`); nodes = accounts, edges = transactions.
- 🔵 Blue = normal, 🟡 Yellow = elevated, 🔴 Red = mule (pulsing)
- Click a node → **Detective Profile Card** with SHAP waterfall + transaction history
- Time-slider animates network evolution

### ⏱️ Early Warning System (EWS)
A secondary binary classifier using 7-day lagged behavioural features (`F2582`, `F321`, `F670`, `F531`) predicts which accounts will be flagged as mules within the next 7 days — giving investigators a **7-day lead time** before peak fraud activity.

### 🛡️ Victim Shield
Backward BFS from a flagged mule node, up to **3 hops**, O(V+E) complexity:
- Layer 1 = direct recipients (typically money mules)
- Layer 2 = consolidation accounts
- Layer 3 = cash-out points
- Drain pattern: outgoing >50% balance in 24h + no reciprocal transactions → **89% precision** in preliminary analysis
- Auto protective freeze queue for identified victims

### 📄 Auto RBI STR Report Generator
One-click PMLA 2002 + RBI KYC-compliant PDF with flagged details, transaction chronology, SHAP justification, network graph evidence, and investigator sign-off — **3–4 hours → <2 seconds**.

#### Sample STR Output

| Field | Value |
|---|---|
| Account ID | ACC-XXXXX-77421 |
| Risk Score / Tier | 87 / CRITICAL (76–100) |
| Transaction Chronology | ₹50,000 inbound (UPI) → ₹25,000 outbound (IMPS) → ₹25,000 outbound (NEFT), rapid splitting within 13 min |
| SHAP Top Features | F3912-TMS Flag (+0.421), F670-Round Amount (+0.187), F2779-Cross-Account (+0.164), F2122-Exit Velocity (+0.143) |
| Compliance Status | PMLA 2002 compliant, auto-generated in 1.8s |

### 📡 Real-Time Regulatory Feed Integration
Tri-source ingestion — (1) cross-channel transaction webhooks, (2) TMS fraud alerts, (3) I4C govt cyber fraud tickets — correlated against the live transaction graph in **<500ms**.

---

## ⚖️ Regulatory Compliance

| Framework | Alignment |
|---|---|
| **PMLA 2002** | Auto STR generation <2s, investigator sign-off fields |
| **RBI Master Direction on KYC** | KYC strength & recency (F3043) in risk score |
| **FATF R-16** | Beneficiary risk profiling via F3836 & F3891 |
| **RBI MuleHunter.AI** | Live across 26 PSBs — MULEEYE mirrors & extends with graph intelligence |
| **IDPIC (Oct 2025)** | I4C feed integration (F3887) plug-in ready |
| **RBI Revised Instructions (March 2026)** | Mandates AI fraud analytics — directly fulfilled |

🔒 **Data Privacy**: All PII salted-and-hashed at ingestion; only anonymised Account IDs enter the ML pipeline. Fully compliant with **DPDP Act 2023** and RBI data localisation requirements.

---

## 🗺️ Production Roadmap

```
PostgreSQL + Redis (sub-50ms) → Kafka event bus → Neo4j / GraphX
→ FastAPI (/score /network /report /alert)
→ Docker + Kubernetes (champion-challenger shadow mode)
→ RBAC + full audit trail
→ Pilot deployment: 2–3 weeks post-hackathon
```

---

## 📅 7-Week Implementation Timeline

| Week | Phase | Milestone |
|---|---|---|
| 1 | Foundation | Clean data + feeds |
| 2 | ML v1 | PR-AUC ≥ 0.75 |
| 3 | ML v2 | 3-layer engine complete |
| 4 | Graph Viz | Interactive demo |
| 5 | Dashboard | Full integration |
| 6 | STR + Polish | Production quality |
| 7 | **Submission (Aug 17)** | **SUBMITTED ✓** |

---

## 👥 Team MULEEYE

*JIS College of Engineering, Kalyani — 1st Year CSE*

| Name | Role | Skills |
|---|---|---|
| Sourav Sarkar | Frontend & Viz Lead | React.js, react-force-graph-2d, Tailwind CSS, WebSockets |
| Sourasis Karak | ML & Backend Lead | Python, XGBoost, FastAPI, scikit-learn, graph analytics |
| Ashish Sarkar | Data & Integration Lead | Pandas, EDA, synthetic data generation, regulatory feeds |
| Sukriti Singh | Research & Presentation Lead | AML compliance, RBI regulatory framework, STR report design |

---

## 📂 Repository

```
github.com/thekarak/Muleeye-BOI-IITH-2026
```

---

## 📜 License

This project was built for the **BOI x IIT Hyderabad Hackathon 2026** (Problem Statement 2). License terms TBD by the team.

---

<p align="center"><b>MULEEYE — Closing the Gap Between Rule-Based Detection and AI-Powered Network Intelligence</b></p>
```

