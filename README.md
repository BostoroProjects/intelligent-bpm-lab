# Intelligent BPM Lab

AI-supported invoice-processing prototype for an FHNW Business Process Management case study involving a **fictional BYD workflow**.

**Live prototype:** https://intelligent-bpm-lab.vercel.app/

## Features

- 15 synthetic invoices, including price and quantity discrepancies, missing purchase orders, and missing goods receipts.
- Three-way matching of supplier invoice, purchase order, and goods receipt information.
- **Live AI:** OpenAI, Claude, DeepSeek, Kimi, or Qwen with a user-supplied API key.
- **Demo (No AI):** deterministic rule-based analysis without API calls or an API key.
- Batch analysis, individual invoice investigation, and comparison of two model outputs.
- Evidence, exception explanations, suggested next steps, and draft supplier emails.
- Synthetic invoice PDF preview and download.
- Simulated registration of invoices classified as correct, including an optional auto-register switch.
- Statistics and CSV evaluation export.

## How it works

1. Choose **Demo (No AI)** or **Live AI**.
2. For Live AI, select a provider/model and enter your API key. The frontend sends structured invoice data to the FastAPI backend, which calls the selected provider.
3. Review classifications and supporting evidence. The model assesses the supplied invoice, PO, and receipt values; the demo mode uses deterministic validation rules.
4. Optionally simulate registration of invoices classified as correct, or export results to CSV.

**API keys:** Keys are kept in the browser's current session state and passed through the backend for the requested provider call; the application does not intentionally persist them. The provider processes the request under its own policies. Do not use real supplier or confidential financial data.

## Technical architecture

- **Frontend:** Next.js, React, TypeScript (`frontend/`)
- **Backend:** Python, FastAPI (`backend/`)
- **Source control:** GitHub
- **Deployment:** Vercel, with frontend/backend services and rewrites defined in `vercel.json`
- **AI integration:** server-side HTTP requests to fixed provider API endpoints

## Run locally

Requirements: Python 3.11+ and Node.js 20+.

Backend:

```bash
cd backend
python -m pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Frontend (in a separate terminal):

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:3000. The frontend calls relative `/api/*` paths, so **local development requires API proxy/routing to the FastAPI server on port 8000**; the production routing is defined in the root Vercel configuration.

## Limitations

- Educational proof of concept using entirely synthetic records, not a real BYD system.
- AI classifications are advisory and require human verification.
- No real ERP integration, payment execution, approval, or supplier email sending. Draft emails open in the user's email client; portal registration is only simulated.
- Invoice PDFs are generated for the fictional examples; the app does not extract data from uploaded PDF documents.
- Provider calls may incur usage charges. API keys are not stored by the app, but the provider receives submitted data.
- Public deployment is not suitable for real financial records without additional authentication, controls, and privacy review.
