# RoadSoS — Golden-Hour Road Safety Companion

**Road Safety Hackathon 2027 · Theme 3: Emergency Care that Saves Crash Victims**  
**Team SuperNova** — Sagar Swain (Team Lead) and Anup Kumar Sahoo

> **Current stage: working proof of concept.** RoadSoS is an installable React PWA with a FastAPI backend, OpenStreetMap emergency lookup, multilingual AI/legal guidance, a first-aid guide and GPS/photo hazard reporting. It has not been field-tested. See [Current status and known limitations](#current-status-and-known-limitations) before running the demo.

**Live links**

- Web app: https://road-sos-eta.vercel.app
- API: https://roadsos-bd10.onrender.com
- API docs: https://roadsos-bd10.onrender.com/docs
- Source: https://github.com/sagarswain-lab/RoadSoS

---

## 1. Theme

**Emergency Care that Saves Crash Victims.** RoadSoS addresses the post-crash golden hour: finding nearby help, sharing a location, acting safely while help is on the way, and preserving rights/evidence afterwards.

## 2. Problem definition

A road crash creates several urgent tasks at once: find the nearest suitable emergency service, communicate the exact location, give safe first aid, and know what to tell police and insurers. These handoffs are fragmented across maps, phone calls, paperwork and guesswork. In India, crash severity reached **36.3 deaths per 100 accidents in 2024**, up from 21.6 in 2005, so timely post-crash response matters.

## 3. Road users and place

Primary users are **crash victims and untrained bystanders** on rural highways, state highways and city roads in India. Rural areas accounted for **70.8% of road deaths in 2024**, where emergency care is often farthest away. Two-wheeler occupants (46.2%) and pedestrians (20.6%) make up more than two-thirds of road deaths. The legal dataset also covers six other BIMSTEC countries (Bangladesh, Bhutan, Myanmar, Nepal, Sri Lanka and Thailand).

## 4. Proposed solution

RoadSoS combines four modules in one low-bandwidth, installable PWA:

| Module | What it does |
|---|---|
| **Emergency** | Maps nearby hospitals, clinics, doctors, police, pharmacies and ambulance stations from OpenStreetMap; shows distance, available phone numbers, and any emergency/healthcare tags. Includes a one-tap SOS that shares the user's map location and the nearest listed service via the native share sheet (WhatsApp fallback). |
| **AI Help** | Multilingual chat for emergency steps, first-aid questions and service questions. For emergency prompts, the real nearby-service list is injected into the prompt and the model is instructed not to invent facility names. |
| **DriveLegal** | Curated road-law data for seven BIMSTEC countries: rights after an accident, what to tell police, insurance steps, common fines and helplines. Answers come from a country-specific prompt over this data. |
| **RoadWatch** | Photo + GPS hazard reporting for potholes, flooding, missing signage, lighting, damaged barriers, debris and erosion. Creates a trackable report ID and assigns a relevant authority contact. Reports are currently stored, not automatically emailed. |

A golden-hour timer tracks elapsed time from SOS activation and is visible across tabs. The full first-aid guide is in [`data/firstaid/guide.md`](data/firstaid/guide.md).

## 5. Novelty

RoadSoS is not a new map or a standalone chatbot. Its novelty is the **integration of the full golden-hour workflow in one zero-licence-cost PWA**:

- Location-first SOS combines live GPS with the nearest listed facility in a single shareable message.
- Emergency AI is **grounded on the real nearby-service list** and explicitly told never to fabricate a hospital — a safety guardrail against a dangerous LLM failure.
- Legal answers use a **curated country-specific JSON knowledge base**, not unconstrained model memory.
- The same app closes the loop from **crash response** to **road-hazard reporting**, producing geotagged reports with a trackable ID.

## 6. Road safety impact

Target outcome: shorter time from crash to actionable help and better-informed bystander action. We do **not** claim lives saved without a field trial. Proposed pilot metrics:

| Metric | Target | How measured |
|---|---|---|
| Time to share location + nearest facility | < 30 seconds | Stopwatch task test with new users |
| Time to identify a nearby emergency service | < 60 seconds | Task test |
| First-aid recall after using the guide | 4/5 steps correct | Teach-back quiz |
| Hazard reports with GPS + photo | ≥ 70% of submissions | RoadWatch records |
| Pilot reach over 3 months in one district | 500 users | Consent + pre/post survey |

RoadSoS supports emergency responders; it does not replace **112/108**, trained responders or professional medical/legal advice.

## 7. Evidence

- **MoRTH 2024 road-accident data cited in the Road Safety Hackathon 2027 brief:** 36.3 deaths per 100 accidents; 70.8% of deaths in rural areas; two-wheeler occupants 46.2% and pedestrians 20.6%; people aged 18–45 accounted for 66.1% of deaths.
- **Emergency facility data:** OpenStreetMap via the Overpass API, with addresses from Nominatim. Local test for Bhubaneswar (20.2961, 85.8245, 5 km radius): **162 services returned in ~1.6 s**.
- **Legal data:** hand-curated educational summaries in [`data/laws/bimstec_laws.json`](data/laws/bimstec_laws.json). They are simplified and should be reviewed by local legal experts before a real deployment.
- **No primary field study or clinical validation has been conducted yet.**

## 8. Feasibility

- **Deployers:** district traffic police, state emergency medical services, highway concessionaires, road-safety NGOs and district administrations.
- **Cost:** no software licence fees or special hardware; users need a browser with GPS. The current stack uses free tiers of Vercel, Render, Groq and OpenStreetMap. Indicative low-volume pilot run cost: **₹0–₹5,000/month**, excluding field training/data validation/support. Validate this estimate with a real pilot owner.
- **Stack:** React 18 + Vite + Tailwind CSS + Leaflet + Vite PWA; FastAPI + SQLite (aiosqlite) + httpx; LangChain + langchain-groq (`openai/gpt-oss-20b`); OpenStreetMap/Overpass + Nominatim.
- **Pilot requirements:** a local emergency-data validation contact, a reviewed first-aid/legal content sign-off, a simple privacy/retention policy for stored chat/report data, and access to representative users.

---

## Architecture

```text
React PWA (Vercel)
  ├── Emergency map + SOS share
  ├── AI chat
  ├── DriveLegal
  └── RoadWatch photo/GPS report
          │ REST /api/*
          ▼
FastAPI backend (Render) ── SQLite (emergency cache, chat, reports)
  ├── /api/emergency/nearby  → Overpass API (3 mirrors)
  ├── /api/emergency/geocode → Nominatim
  ├── /api/chat              → Groq LLM via LangChain
  ├── /api/legal             → Groq LLM + local BIMSTEC JSON
  └── /api/report            → SQLite report record
```

Key backend files: `backend/app/main.py`, `backend/app/api/`, `backend/app/services/`, `backend/app/database.py`.  
Key frontend files: `frontend/src/App.jsx`, `frontend/src/pages/`, `frontend/src/components/`, `frontend/src/services/api.js`.

## Setup and run

### Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS/Linux
pip install -r requirements.txt
copy .env.example .env         # Windows; cp on macOS/Linux
# Edit .env and add GROQ_API_KEY
uvicorn app.main:app --reload --port 8000
```

Check http://localhost:8000/health and http://localhost:8000/docs.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. By default the frontend calls `http://localhost:8000`; set `VITE_API_URL` in `frontend/.env` to point elsewhere.

## Current status and known limitations

Please read before evaluating the live demo:

1. **Hosted AI model needs redeploying.** The repository now uses Groq's `openai/gpt-oss-20b` directly. The currently hosted Render service may still be running the previous code that requested the retired `llama-3.1-8b-instant` model until it is redeployed from this source.
2. **Overpass can be slow or intermittent.** The backend tries three public Overpass servers. A local lookup worked (162 services); a hosted Render test for Bhubaneswar initially returned zero and later returned 162 after the query was cached/warmed. Retry or use the local backend for the demo.
3. **OSM data is not verified capacity.** A listed hospital may be a small clinic; `emergency=yes` or healthcare tags are shown when present, but live bed/ED availability and 24×7 status are not known. Some OSM entries can be duplicated or mis-tagged.
4. **RoadWatch does not email authorities.** It stores the report and assigns an authority contact string in the response; actual outbound email/dispatch is not implemented.
5. **Offline mode is limited.** The PWA caches the app shell and some API/map responses, but live emergency lookups and AI need connectivity.
6. **Legal and first-aid content is general information.** It is not a substitute for professional advice and has not been legally/medically reviewed for every country.
7. **Testing is basic.** `backend/test_osm.py` is a manual OSM check; there is no full automated test suite. No field trial has been run.

## Included submission documents

- [`docs/RoadSoS_Idea_Submission_2027.docx`](docs/RoadSoS_Idea_Submission_2027.docx)
- [`docs/RoadSoS_Pitch_Deck_2027.pdf`](docs/RoadSoS_Pitch_Deck_2027.pdf)
- Demo video and Google Drive repository folder are submitted separately through the Unstop form.

## Team

- **Sagar Swain** — Team Lead; full-stack development, deployment and AI integration.
- **Anup Kumar Sahoo** — Team Member.

Licensed under the MIT License; see [`LICENSE`](LICENSE).
