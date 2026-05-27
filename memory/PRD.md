# Celesta Glow — PRD (Cloned)

## Problem Statement (verbatim)
Clone this repo https://github.com/veegalenterprises-sudo/Sd.git, this is the already builded one link https://build-stage-42.preview.emergentagent.com — copy it without any questions.

## What was done (2026-01)
- Cloned `veegalenterprises-sudo/Sd` into `/app` (backend, frontend, memory, tests, scripts).
- Preserved protected env vars (`backend/.env` MONGO_URL/DB_NAME/CORS_ORIGINS, `frontend/.env` REACT_APP_BACKEND_URL).
- Installed Python deps (`pip install -r requirements.txt`) and frontend deps (`yarn install`).
- Restarted supervisor — backend (FastAPI, :8001) and frontend (CRA, :3000) both running.
- Verified homepage renders (Celesta Glow storefront, hero + category cards + product carousel).

## Architecture
- Backend: FastAPI + Motor (MongoDB), routes for products, orders, admin, customer auth, reviews, image-AI, landing pages, gift cards, consultations, i18n, bulk import.
- Frontend: React 19 + CRA/Craco + Tailwind + Radix UI + lucide-react.
- Razorpay, Cloudinary, SendGrid, Delhivery, WhatsApp integrations are present but **inactive until corresponding env vars are added** (warnings logged on startup).

## Backlog (P1)
- Add API keys for Razorpay / Cloudinary / SendGrid / Delhivery / WhatsApp if those flows are needed.
- Seed admin password via `ADMIN_PASSWORD` env (default `celestaglow2024`).
