# RFQ SQS — Frontend Mock (Next.js + Tailwind)

A beautiful, browser-only prototype with:
- Organizer & Supplier **Onboarding**
- **RFQ creation**: Event name, Event date, Expected attendance, Services (multi), optional Region, Due date
- **Auto‑invites**: Matches suppliers by services (+ region) and caps at **50**
- **Dashboard** with metrics and RFQ table
- **RFQ detail** with invite links and quotes
- **Supplier** page to submit quotes via invite token

No backend required — data is saved in `localStorage`.

## Run
```bash
npm i
npm run dev
# open http://localhost:3000
```
