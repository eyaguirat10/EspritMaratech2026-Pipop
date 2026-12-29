# Omnia

A platform for a Tunisian charity: it shows which families need help first, plans the visits and keeps track of the aid given. Made by the Pipop team at Esprit Maratech 2026.

![The admin dashboard](docs/screenshots/dashboard.png)

**Made with** Vue 3, Vuetify, NestJS, PostgreSQL, FastAPI, EasyOCR, VGG-Face and MediaPipe.

The families, volunteers and amounts in these screenshots are invented.

## The admin side

Every family gets a score out of 100, and the list puts the most urgent ones first.

![Families sorted by score](docs/screenshots/families.png)

| Part of the score | Points | What counts |
|---|---|---|
| Money | 40 | Income for the size of the family, work situation |
| Health | 30 | Medical visits, medication, illness, relatives who need care |
| Social situation | 20 | Housing, displacement, elderly or disabled people and children at home |
| Urgency | 10 | Time since the last aid |

The score follows fixed rules written in `ml-service/models/vulnerability_scorer.py`, so it can always be explained. From 80 points a family is marked as critical.

The map shows where the needs are, by governorate.

![Map of the families](docs/screenshots/map.png)

| Planning the visits | Reports, with PDF export |
|---|---|
| ![Planning](docs/screenshots/planning.png) | ![Reports](docs/screenshots/reports.png) |

## The public site

![Home page](docs/screenshots/home.png)

It is made to be usable by everyone: a voice assistant reads the pages aloud, and the page can be moved with hand gestures in front of the camera. Members can sign in with their face and scan a medical prescription to keep its text.

| Prescription scanner | Sign in, by password or by face |
|---|---|
| ![Prescription scanner](docs/screenshots/prescriptions.png) | ![Sign in](docs/screenshots/login.png) |

## Run it

You need Node.js 18 or later, Python 3.9 or later and PostgreSQL. Copy each `.env.example` to `.env` and fill it in first.

```bash
# API, on http://localhost:3000
cd backend/omnia-backend
npm install
npm run start:dev

# Scoring, prescriptions and faces, on http://localhost:8001
cd ml-service
pip install -r requirements.txt
python main.py

# Admin side, on http://localhost:5173/spike-vue-free/
cd frontend/backoffice
npm install --legacy-peer-deps
npm run dev

# Public site, on http://localhost:5174
cd frontend/frontoffice
npm install
npm run dev -- --port 5174
```

`docker-compose.yml` describes the database, the API and the scoring service together.

## Where things are

| Path | What it is |
|---|---|
| `frontend/frontoffice/` | The public site |
| `frontend/backoffice/` | The admin side |
| `backend/omnia-backend/` | The API |
| `ml-service/` | Scoring, prescription reading and face recognition |
| `TECHNICAL-IMPLEMENTATION.md` | How the parts work together |

## Limits

- Built during a competition. Some pages of the public site still have placeholder pictures.
- On the dashboard, the volunteer engagement (64%) and the aid validation (92%) are fixed example numbers.
- Faces and prescriptions are sensitive data. A real use would need clear consent and secure storage.

## Team

Made by the Pipop team. The original repository is [Amzilynn/EspritMaratech2026-Pipop](https://github.com/Amzilynn/EspritMaratech2026-Pipop). The two sites started from the Charifit template by Colorlib and the Spike Vue template.
