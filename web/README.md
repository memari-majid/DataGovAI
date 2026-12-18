# DataGovAI web

Implementation of the GRS chatbot.

- How it works: **[root README](../README.md)**
- **Demo and local testing:** [root README](../README.md#try-the-demo)
- Plan: [`docs/development/plan.md`](../docs/development/plan.md)

```bash
cd web
cp .env.example .env.local
npm install
npm run db:push
npm run ingest -- --limit 20
npm run seed:admin
npm run dev
```
