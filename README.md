# Omnia

A platform for a Tunisian charity: it shows which families need help first, explains why, and plans the visits. Made by the Pipop team at Esprit Maratech 2026.

![Families sorted by priority, with the reasons for the score](docs/screenshots/families.png)

## Try it

Download the repository and open `demo/index.html` in a browser. There is nothing to install. All families and scores are invented.

![The visits of the week](docs/screenshots/visits.png)

## The idea

- **Priority score** from money, health and social situation, so help goes where it matters most.
- **Easy to use for everyone,** with a voice assistant, strong contrast and sign-in by face.
- **Medical prescriptions** read by OCR and kept in one place.
- **Dashboard** for the people who manage the association and the field teams.

## The platform

| Part | Technology |
|---|---|
| Public site and admin dashboard | Vue 3 |
| API | NestJS, PostgreSQL |
| Scoring, OCR and face recognition | FastAPI, EasyOCR, VGG-Face |

## What is in this repository

| Path | What it is |
|---|---|
| `demo/` | The demo page above |
| `frontend/frontoffice/` | Starting point of the public site, from the Charifit template by Colorlib |
| `frontend/backoffice/` | Starting point of the dashboard, from the Spike Vue template |

The API and the scoring service are not in this repository. To run the dashboard starting point:

```bash
cd frontend/backoffice
npm install --legacy-peer-deps
npm run dev
```
