# 🛵 GigShield — AI-Powered Parametric Income Protection for India's Delivery Partners

> **Guidewire DEVTrails 2026 | Phase 1 Submission**
> *Safeguarding the heartbeat of India's digital economy — one delivery partner at a time.*

---

## 📌 Table of Contents

1. [The Problem](#1-the-problem)
2. [Our Persona](#2-our-persona--food-delivery-partners-zomatoswiggy)
3. [Persona-Based Scenarios & Application Workflow](#3-persona-based-scenarios--application-workflow)
4. [Weekly Premium Model](#4-weekly-premium-model)
5. [Parametric Triggers](#5-parametric-triggers)
6. [Platform Justification — Mobile-First PWA](#6-platform-justification--mobile-first-pwa)
7. [AI/ML Integration Plan](#7-aiml-integration-plan)
8. [Tech Stack & Development Plan](#8-tech-stack--development-plan)
9. [6-Week Roadmap](#9-6-week-roadmap)
10. [Team](#10-team)

---

## 1. The Problem

India has **12+ million gig delivery workers** operating on platforms like Zomato, Swiggy, Zepto, Amazon, and Blinkit. These workers earn ₹15,000–₹30,000/month and operate purely on a per-delivery commission model. **They have zero income protection** against external disruptions they cannot control.

When a cyclone hits Mumbai, when AQI crosses 400 in Delhi, when a curfew is declared in a city zone — the delivery partner's income drops to ₹0. They still have rent, EMIs, and family to feed.

**The gap:** Traditional insurance ignores this cohort. There is no product that parametrically protects a delivery partner's *income* — not their health, not their vehicle — just their daily wages.

**GigShield** fills this gap with an AI-powered, fully automated, zero-friction parametric income insurance product designed from the ground up for India's delivery workforce.

---

## 2. Our Persona — Food Delivery Partners (Zomato/Swiggy)

### Why Food Delivery?

We chose **Food Delivery Partners (Zomato / Swiggy)** as our primary persona because:

| Factor | Detail |
|---|---|
| **Scale** | ~5 million active food delivery partners in India (largest single cohort) |
| **Earnings Pattern** | ₹600–₹1,200/day; highly weather-sensitive (rain kills food delivery demand) |
| **Disruption Sensitivity** | Extreme weather is the #1 income disruptor — rain, heat, floods |
| **Tech Affinity** | Already operating fully on smartphones — easy to onboard on a mobile app |
| **Weekly Payout Cycle** | Zomato/Swiggy settle earnings weekly — aligns perfectly with our weekly insurance model |

### Persona Profile: Ravi, 28, Bangalore

> *"I make ₹900 on a good day. But last rainy season, I had 6 bad days in two weeks — I lost ₹5,400. No one paid me for that."*

- **Location:** Koramangala, Bangalore
- **Vehicle:** Two-Wheeler
- **Avg. Daily Rides:** 18–22 deliveries
- **Avg. Weekly Income:** ₹5,600
- **Digital Payments:** Uses UPI daily; comfortable with GPay/PhonePe
- **Disruptions Faced:** Heavy rain (6+ rainy days/month), extreme heat in summer, occasional curfews
- **Pain Point:** No recourse when rain halts deliveries for 3+ consecutive days

---

## 3. Persona-Based Scenarios & Application Workflow

### Scenario A — Monsoon Disruption (Primary Use Case)

**Trigger Condition:** Rainfall > 64.5 mm/day (IMD Heavy Rain threshold) in the worker's active delivery zone.

```
[Ravi opens GigShield app]
       │
       ▼
[Weekly Plan Active: ₹49/week — purchased Sunday 11 PM]
       │
       ▼
[Monday 3 PM: IMD API reports rainfall = 87mm in Koramangala zone]
       │
       ▼
[GigShield AI Engine: Parametric Trigger FIRED]
       │
       ▼
[System cross-checks Ravi's GPS activity — confirms no deliveries from 1 PM - 6 PM]
       │
       ▼
[Fraud Detection: Location valid, pattern normal, no duplicate claim]
       │
       ▼
[Claim AUTO-APPROVED — Zero human intervention]
       │
       ▼
[₹300 credited to Ravi's UPI ID within 90 seconds]
       │
       ▼
[Push Notification: "GigShield paid you ₹300 for 5 lost hours today 🌧️"]
```

**Result:** Ravi never filed a claim. He never called anyone. The money came automatically.

---

### Scenario B — Extreme Heat Wave

**Trigger Condition:** Temperature > 43°C in the worker's city for 3+ consecutive hours during peak delivery window (10 AM – 2 PM).

- **Parameters Monitored:** OpenWeatherMap API, IMD heat wave alerts
- **Payout Logic:** ₹200 per heat-affected day (afternoon peak hours lost)
- **Fraud Guard:** Worker must have had at least 2 rides in the morning (proves they were active) + no rides logged during heat period

---

### Scenario C — Local Curfew / Zone Closure

**Trigger Condition:** Official government curfew notification OR verified zone closure (pulled from news API / government alerts) in worker's registered delivery zone.

- **Parameters Monitored:** Government emergency alerts API, news feed NLP scan
- **Payout Logic:** Full day payout — ₹600 (max daily cap)
- **Fraud Guard:** Zone-level geo-fence verification; cross-check against platform delivery activity data for the zone

---

### Core Application Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                    GIGSHIELD PLATFORM                        │
│                                                             │
│  [ONBOARDING]                                               │
│  Worker Registration → KYC (Aadhaar + Platform ID) →       │
│  Risk Profiling (AI) → Zone Assignment → Profile Created    │
│                          │                                  │
│  [WEEKLY PLAN SELECTION]                                    │
│  Choose Coverage Tier → Premium Auto-Calculated (AI) →      │
│  UPI Payment → Coverage Activated (Sunday 12 AM)           │
│                          │                                  │
│  [REAL-TIME MONITORING ENGINE]                              │
│  Weather APIs + Gov Alerts → Zone-Level Risk Score →        │
│  Parametric Trigger Evaluation (every 15 mins)              │
│                          │                                  │
│  [CLAIM LIFECYCLE — FULLY AUTOMATED]                        │
│  Trigger Fired → Worker GPS Validated → Fraud Check →       │
│  Auto-Approve → UPI Payout (< 2 mins) → Notification       │
│                          │                                  │
│  [DASHBOARD]                                                │
│  Worker View: Weekly earnings protected, claim history      │
│  Admin View: Loss ratios, fraud flags, heat maps            │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Weekly Premium Model

### Why Weekly?

Gig workers live week-to-week. Asking for annual or monthly premiums creates an affordability barrier. Zomato/Swiggy settle payments weekly — so our insurance renewal is **seamlessly aligned** with the worker's income cycle. Workers buy coverage **after getting paid** (typically Sunday evening), and coverage runs **Monday 12:00 AM to Sunday 11:59 PM**.

### Premium Calculation Framework (AI-Driven)

The weekly premium is **not static**. It is dynamically computed by our AI Risk Engine based on the following inputs:

| Input Factor | Weight | Description |
|---|---|---|
| **Historical Rainfall (Zone)** | 30% | 3-year IMD rain data for the registered delivery zone |
| **Worker Activity Score** | 20% | Avg. hours/deliveries per week — more active = higher coverage eligibility |
| **Heat Wave Risk Index** | 20% | NOAA + IMD seasonal heat forecasts for the city |
| **Social Disruption Score** | 15% | Past curfew/strike frequency in the zone |
| **Claim History** | 15% | Individual's past claim frequency (no-claim discount applied) |

### Premium Tiers — Food Delivery Partners

| Tier | Weekly Premium | Max Weekly Payout | Disruptions Covered | Target Worker |
|---|---|---|---|---|
| **🟢 Basic Shield** | ₹29/week | ₹800 | Rain (Heavy only) | Part-time riders (< 30 hrs/week) |
| **🔵 Pro Shield** | ₹49/week | ₹1,500 | Rain + Heat Wave | Full-time riders (30–50 hrs/week) |
| **🟣 Max Shield** | ₹79/week | ₹2,500 | Rain + Heat + Curfew | Power riders (50+ hrs/week) |

### No-Claim Bonus (NCB)

Workers who complete 4 consecutive weeks without a claim receive a **10% premium discount** the following week — incentivising honest usage and building long-term loyalty.

### Actuarial Justification

- **Bangalore (Monsoon Zone):** Avg. 68 rain-disrupted workdays/year → expected claim frequency ~18%
- **Delhi (Heat/Pollution Zone):** Avg. 45 heat-disrupted days/year → expected claim frequency ~12%
- **Pro Shield (₹49/week):** Expected annual premium = ₹2,548 | Expected annual claims = ₹1,200 | **Loss Ratio = 47%** (healthy for a parametric product)

---

## 5. Parametric Triggers

Parametric insurance **removes subjectivity**. The payout is 100% data-driven — no claims adjuster, no paperwork, no disputes.

### Trigger Definitions

| Trigger | Data Source | Threshold | Payout | Tier |
|---|---|---|---|---|
| **Heavy Rain** | IMD API + OpenWeatherMap | ≥ 64.5 mm/day in delivery zone | ₹300/day | Basic+ |
| **Extreme Flood** | IMD Flood Watch API | Red Alert issued for the zone | ₹600/day | Basic+ |
| **Heat Wave** | OpenWeatherMap + IMD | ≥ 43°C for 3+ hrs (10 AM–2 PM) | ₹200/day | Pro+ |
| **Severe Pollution (AQI)** | CPCB Air Quality API | AQI > 400 (Severe) for 4+ hrs | ₹200/day | Pro+ |
| **Zone Curfew** | Govt. Alerts + News NLP | Official curfew in registered zone | ₹600/day | Max |
| **App Outage (Platform)** | Zomato/Swiggy Status API | Platform outage > 3 hrs | ₹150/day | Max |

### Trigger Validation Pipeline

```
External Data Source (API Call every 15 mins)
          │
          ▼
    Threshold Check
    (Has condition crossed the trigger level?)
          │
    YES ──▼───── NO → Continue Monitoring
          │
    Worker GPS Check
    (Was the worker in the affected zone during the event?)
          │
    YES ──▼───── NO → Trigger Not Applied
          │
    Activity Validation
    (Was the worker working / attempting to work? — excludes pre-planned leave)
          │
    YES ──▼───── NO → Trigger Not Applied
          │
    Fraud Score Evaluation (ML Model)
    (Anomaly score < threshold? — No GPS spoofing, no duplicate, no pattern mismatch)
          │
    PASS ─▼───── FAIL → Flag for Review
          │
    AUTO-APPROVE CLAIM + INITIATE PAYOUT
```

---

## 6. Platform Justification — Mobile-First PWA

### Decision: Progressive Web App (PWA) — Mobile-First

We chose a **Progressive Web App (PWA)** over a native mobile app or web-only solution for the following reasons:

| Consideration | Our Choice | Rationale |
|---|---|---|
| **Device Reality** | Mobile-First | 98% of delivery partners use smartphones; very few use PCs |
| **Distribution** | PWA (no app store) | Delivery partners are hesitant to download apps from unknown developers. PWA installs directly from a link shared via WhatsApp |
| **Offline Capability** | PWA Service Worker | Partners often work in low-connectivity zones; PWA caches key UI and data |
| **Cost** | Single Codebase | One React PWA serves Android & iOS — no dual-platform native cost |
| **Notification** | Web Push Notifications | PWA supports push notifications for claim alerts without native app |
| **Payments** | UPI Deep Link | PWA can trigger UPI payment apps natively on Android |

---

## 7. AI/ML Integration Plan

### Module 1: Dynamic Premium Engine (Week 3 focus)

**Algorithm:** Gradient Boosting Regressor (XGBoost)

**Training Data:**
- IMD historical weather data (2020–2025) for 15 Indian cities
- Synthetic delivery activity data (generated for training)
- Zone-level disruption history

**Features:**
```python
features = [
    'zone_avg_rainfall_3yr',     # IMD historical
    'zone_heat_index',           # NOAA seasonal
    'worker_avg_weekly_hours',   # Platform activity
    'worker_active_months',      # Loyalty/tenure
    'zone_strike_history_count', # Social disruption
    'prior_claim_count',         # Individual history
    'city_flood_risk_score',     # IMD zone risk
]
target = 'optimal_weekly_premium_inr'
```

**Output:** Weekly premium in ₹ per worker per zone, re-calculated every Sunday at 8 PM.

---

### Module 2: Fraud Detection Engine (Week 5 focus)

**Algorithm:** Isolation Forest (unsupervised anomaly detection) + Rule-based layer

**Signals Monitored:**
- GPS location consistency (is the worker actually in the claimed zone?)
- GPS trajectory analysis (is the GPS data real or spoofed?)
- Delivery completion timeline (if worker "couldn't work", are there deliveries logged?)
- Claim frequency outliers (is this worker claiming 5x more than zone peers?)
- Historical pattern break (new behaviour pattern post-policy activation?)

**Fraud Score:** 0.0 (clean) → 1.0 (high fraud probability). Score > 0.75 → flag for manual review.

---

### Module 3: Predictive Risk Dashboard (Week 5-6 focus)

**Algorithm:** LSTM Time-Series Forecasting

**Purpose:** Predict next week's claim volume and cost for the insurer's admin dashboard.

**Inputs:**
- 7-day weather forecast (OpenWeatherMap)
- Seasonal patterns from training data
- Current active policy count by zone

**Output:** "Next week, Zone: Koramangala, Bangalore — Expected claims: 1,247 | Expected payout: ₹3.7L"

---

### Module 4: Onboarding Risk Profiler (Week 3 focus)

**Algorithm:** K-Means Clustering (risk segmentation)

**Purpose:** At onboarding, classify new worker into a risk bucket (Low / Medium / High) based on:
- Delivery zone (IMD weather risk zone)
- Vehicle type (two-wheeler vs. three-wheeler)
- Working hours declaration
- City tier

**Output:** Directly determines which premium tier is surfaced first in the app.

---

## 8. Tech Stack & Development Plan

### Frontend

| Technology | Purpose |
|---|---|
| **React 18 + Vite** | Fast, component-based PWA frontend |
| **Tailwind CSS** | Responsive, mobile-first styling |
| **React Query** | Real-time data fetching + caching |
| **Zustand** | Lightweight global state management |
| **PWA (Workbox)** | Service worker, offline support, push notifications |
| **Recharts** | Analytics dashboard visualizations |

### Backend

| Technology | Purpose |
|---|---|
| **Node.js + Express** | REST API server |
| **Python FastAPI** | AI/ML microservice (premium engine, fraud detection) |
| **PostgreSQL** | Primary data store (workers, policies, claims) |
| **Redis** | Real-time trigger event queue + caching |
| **Firebase** | Push notifications + Auth (phone OTP) |

### AI/ML Stack

| Technology | Purpose |
|---|---|
| **scikit-learn** | XGBoost premium engine, Isolation Forest fraud detection |
| **TensorFlow/Keras** | LSTM predictive dashboard |
| **Pandas + NumPy** | Data preprocessing pipeline |

### External APIs

| API | Purpose | Mode |
|---|---|---|
| **OpenWeatherMap** | Real-time weather + 7-day forecast | Free tier |
| **India Meteorological Dept. (IMD)** | Official rain/flood alerts | Public API |
| **CPCB Air Quality** | AQI monitoring | Public API |
| **Razorpay (Test Mode)** | UPI payout simulation | Sandbox |
| **Firebase Cloud Messaging** | Push notifications | Free tier |

### Infrastructure & DevOps

| Technology | Purpose |
|---|---|
| **Docker + Docker Compose** | Containerized local development |
| **GitHub Actions** | CI/CD pipeline (lint, test, build) |
| **Render / Railway** | Free-tier cloud deployment for demo |

---

## 9. 6-Week Roadmap

### Phase 1 — Ideation & Foundation (March 4–20) ✅ *CURRENT*

- [x] Problem research and persona deep-dive (Zomato/Swiggy delivery partner)
- [x] Weekly premium model design and actuarial framework
- [x] Parametric trigger definitions and validation pipeline design
- [x] AI/ML architecture plan (all 4 modules scoped)
- [x] Tech stack finalized — React PWA + Node + Python FastAPI
- [x] GitHub repository initialized with README
- [ ] 2-minute strategy video recorded and uploaded

### Phase 2 — Automation & Protection (March 21 – April 4) 🔜

| Week | Focus | Deliverables |
|---|---|---|
| **Week 3** | Core Backend + AI Premium Engine | Worker registration API, policy CRUD, AI premium engine v1, XGBoost model trained on synthetic data |
| **Week 4** | Claims + Parametric Engine | Weather API integration, trigger monitoring cron, auto-claim creation, Razorpay payout mock |

### Phase 3 — Scale & Optimise (April 5–17) 🔜

| Week | Focus | Deliverables |
|---|---|---|
| **Week 5** | Fraud Detection + Dashboard | Isolation Forest deployed, admin dashboard with loss ratios, worker dashboard with coverage tracker |
| **Week 6** | Polish + Final Submission | End-to-end demo scenario (simulated rainstorm → auto-payout), 5-min video, pitch deck |

---

## 10. Team

> *DEVTrails 2026 — Guidewire Hackathon*

Built with ❤️ for India's 12 million invisible workforce.

---

## 📎 Appendix

### Key Compliance Notes

- ✅ **Coverage scope strictly limited to INCOME LOSS** — no health, life, vehicle, or accident coverage
- ✅ **Weekly pricing model** — all tiers priced per week, no monthly/annual lock-in
- ✅ **Parametric triggers only** — no manual claim filing required from the worker
- ✅ **Fraud detection built-in** — GPS validation, anomaly detection, duplicate prevention

### Glossary

| Term | Definition |
|---|---|
| **Parametric Insurance** | Insurance that pays automatically when a pre-defined data trigger is hit, without manual claim filing |
| **Loss Ratio** | (Total Claims Paid / Total Premiums Collected) × 100 — healthy range for parametric is 35–60% |
| **IMD** | India Meteorological Department — government weather authority |
| **AQI** | Air Quality Index — CPCB standard for air pollution measurement |
| **PWA** | Progressive Web App — web app with native app-like capabilities |
| **NCB** | No Claim Bonus — discount for claim-free weeks |

---

*Last Updated: March 20, 2026 | Guidewire DEVTrails 2026 — Phase 1 Submission*
