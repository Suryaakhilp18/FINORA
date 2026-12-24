# FINORA

Compare a purchase with your monthly commitments before you pay. FINORA models the effect of a one-time expense or an EMI on cash flow, savings and goal dates.

![React](https://img.shields.io/badge/React-202C3B?style=for-the-badge&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-007E72?style=for-the-badge&logo=fastapi&logoColor=white) ![Python](https://img.shields.io/badge/Python-356890?style=for-the-badge&logo=python&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-086C87?style=for-the-badge&logo=tailwindcss&logoColor=white)

[**Client guide**](./frontend/README.md) · [**Calculator**](./backend/app/financial_engine/calculator.py) · [**Presentation**](./PRESENTATION_DECK.md)

## Try a decision

Start with the demo profile and ask whether a ₹6,000 monthly payment fits for six months. Review the calculation, change the amount in the simulator, then check how a drop in income affects the same plan.

## Local development

Use Python in a virtual environment and Node.js with npm. Start each terminal at the repository root.

**API** — Copy [backend/.env.example](./backend/.env.example) to `backend/.env` and configure `GEMINI_API_KEY` for Gemini features. Keep secrets on the server.

```sh
cd backend
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

Check [service health](http://localhost:8000/health) or explore the [API documentation](http://localhost:8000/docs).

**Dashboard**

```sh
cd frontend
npm ci
npm run dev
```

Open the Vite URL. The client defaults to `http://localhost:8000`.

## Interpreting the output

The [financial engine](./backend/app/financial_engine/) handles calculations. [Gemini integration](./backend/app/ai/gemini_service.py) provides language assistance. The [server store](./backend/app/database/store.py) keeps records in memory, and the [client](./frontend/src/services/api.ts) can use sample responses when requests fail.

Use fictional data for demonstrations. Projections depend on the assumptions you enter and are for educational use.

License — MIT.
