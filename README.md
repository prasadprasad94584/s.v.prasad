# AI Digital Civic System

A full-stack ML-powered civic scoring and rewards platform for gated communities.

## Quick Start

### 1. Backend Setup
```bash
cd backend
pip install -r requirements.txt

# Generate dataset
cd data
python generate_dataset.py
cd ..

# Train ML model
python -m models.train_model

# Start API server (from project root)
cd ..
uvicorn backend.main:app --reload --port 8000
```

### 2. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173 — API runs at http://localhost:8000/docs

## Architecture
- **Backend**: Python FastAPI + Random Forest ML model
- **Frontend**: React + Vite + Recharts
- **ML Model**: Random Forest Regressor — predicts Civic Score (0–1000) from 8 behavioral attributes

## Civic Attributes
| Attribute | Description |
|---|---|
| Power Consumption | Energy efficiency (lower = better) |
| Helmet Usage | % of rides wearing helmet |
| Public Transport Use | % commutes via public transport |
| Fuel Consumption | Fuel efficiency (lower = better) |
| Waste Management | Waste segregation score |
| Queue Discipline | Queuing behavior rating |
| Volunteering Hours | Monthly community service hours |
| Property Respect | Public property care score |

## Score Tiers & Rewards
| Tier | Score | Rewards |
|---|---|---|
| 🥇 Platinum | 800–1000 | Free Gym + Pool + Park + ₹500 Coupon |
| 🥈 Gold | 600–799 | Free Pool + Park + ₹250 Coupon |
| 🥉 Silver | 400–599 | Free Park + ₹100 Coupon |
| 🔵 Bronze | 200–399 | Park Discount |
| ⚪ Unranked | 0–199 | No rewards yet |
