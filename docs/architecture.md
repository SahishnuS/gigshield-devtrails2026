# GigShield — System Architecture

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          GIGSHIELD PLATFORM                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────────────┐  │
│   │   PWA App    │    │  Admin Panel │    │   Worker Dashboard   │  │
│   │ (React/Vite) │    │  (React Web) │    │    (React/Vite)      │  │
│   └──────┬───────┘    └──────┬───────┘    └──────────┬───────────┘  │
│          │                   │                        │             │
│          └───────────────────┴────────────────────────┘             │
│                              │                                      │
│                    ┌─────────▼─────────┐                            │
│                    │   API Gateway      │                            │
│                    │  (Node.js/Express) │                            │
│                    └─────────┬─────────┘                            │
│                              │                                      │
│         ┌────────────────────┼────────────────────┐                 │
│         │                    │                    │                 │
│  ┌──────▼──────┐   ┌────────▼────────┐  ┌────────▼────────┐        │
│  │  Auth API   │   │  Policy & Claims│  │   AI/ML Service │        │
│  │  (Firebase  │   │  Service (Node) │  │  (Python FastAPI│        │
│  │  Phone OTP) │   │                 │  │                 │        │
│  └─────────────┘   └────────┬────────┘  └────────┬────────┘        │
│                             │                    │                  │
│                   ┌─────────▼─────────┐          │                  │
│                   │  PostgreSQL DB    │          │                  │
│                   │  (Workers,        ◄──────────┘                  │
│                   │   Policies,       │                             │
│                   │   Claims, Payouts)│                             │
│                   └───────────────────┘                             │
│                                                                     │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │                PARAMETRIC TRIGGER ENGINE                    │   │
│   │  (Node.js cron — runs every 15 minutes)                     │   │
│   │                                                             │   │
│   │  OpenWeatherMap API → Threshold Check → GPS Validation →   │   │
│   │  Fraud Score (ML) → Auto-Approve → Razorpay Payout Mock    │   │
│   └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

## Component Breakdown

### Frontend (src/frontend/)
- `onboarding/` — Registration, KYC, risk profile display
- `dashboard/` — Worker weekly coverage view, claim history
- `policy/` — Plan selection, premium display, payment flow
- `admin/` — Loss ratios, fraud flags, predictive analytics

### Backend (src/backend/)
- `routes/` — auth, workers, policies, claims, payouts
- `services/` — policy engine, trigger monitor, payout processor
- `db/` — PostgreSQL schema, migrations
- `cron/` — Parametric trigger scheduler (15-min intervals)

### AI/ML Service (src/ai/)
- `premium_engine/` — XGBoost model training + inference API
- `fraud_detector/` — Isolation Forest model + rule layer
- `forecaster/` — LSTM next-week claims predictor
- `risk_profiler/` — K-Means onboarding segmentation

## Data Flow — Claim Lifecycle

```
1. Cron Job (every 15 min)
   └── Fetch weather for all active worker zones
       └── Compare against trigger thresholds
           └── IF triggered:
               ├── Query active policies in zone
               ├── For each worker: check GPS activity
               │   └── ML fraud score evaluation
               │       └── IF score < 0.75 (clean):
               │           ├── Create claim record (DB)
               │           ├── Send payout request (Razorpay test)
               │           └── Push notification (FCM)
               └── Log event in trigger_events table
```

## Database Schema (Core Tables)

```sql
-- Workers (delivery partners)
CREATE TABLE workers (
  id UUID PRIMARY KEY,
  phone VARCHAR(15) UNIQUE,
  aadhaar_hash VARCHAR(64), -- hashed
  platform_id VARCHAR(50), -- Zomato/Swiggy worker ID
  platform VARCHAR(20), -- 'zomato', 'swiggy', 'amazon', etc.
  zone_id UUID REFERENCES zones(id),
  upi_id VARCHAR(100),
  risk_tier VARCHAR(10), -- 'low', 'medium', 'high'
  created_at TIMESTAMP DEFAULT NOW()
);

-- Insurance Policies
CREATE TABLE policies (
  id UUID PRIMARY KEY,
  worker_id UUID REFERENCES workers(id),
  tier VARCHAR(20), -- 'basic', 'pro', 'max'
  weekly_premium_inr DECIMAL(8,2),
  max_weekly_payout_inr DECIMAL(8,2),
  coverage_start TIMESTAMP,
  coverage_end TIMESTAMP,
  status VARCHAR(20), -- 'active', 'expired', 'cancelled'
  created_at TIMESTAMP DEFAULT NOW()
);

-- Claims (auto-generated by parametric engine)
CREATE TABLE claims (
  id UUID PRIMARY KEY,
  policy_id UUID REFERENCES policies(id),
  worker_id UUID REFERENCES workers(id),
  trigger_type VARCHAR(50), -- 'heavy_rain', 'heat_wave', 'curfew', etc.
  trigger_value DECIMAL, -- actual measured value (e.g. 87.3 mm)
  payout_inr DECIMAL(8,2),
  fraud_score DECIMAL(4,3),
  status VARCHAR(20), -- 'approved', 'flagged', 'rejected'
  payout_ref VARCHAR(100), -- Razorpay transaction reference
  created_at TIMESTAMP DEFAULT NOW()
);
```
