<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset=".github/images/cover.jpg">
  <source type="image/avif" srcset=".github/images/cover.avif">
  <img src=".github/images/cover.webp" width="100%" alt="Vigil: triage for a property manager's inbox">
</picture>

<p align="center">Triage for a property manager's inbox, built in one hour at Lafayette x HackNC.</p>

## Request inbox

```
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m uvicorn app.main:app --port 8000
```

Open http://localhost:8000. Copy `.env.example` to `.env` and set `GEMINI_API_KEY` and `OPENROUTER_API_KEY`. Track files load from `../data/experienced`.

Jev classifies every message. Gemini writes a draft only for emergencies and leasing. Paste-ready pitch messages are in `DEMO.md`.
