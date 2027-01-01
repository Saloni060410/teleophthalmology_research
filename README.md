# Teleophthalmology service

**Live app:** https://teleopthamalogy-service.vercel.app

A remote doctor registers a patient, writes the complaints and history, and takes a macro-lens photo of the eye.
The photo is checked in the browser before it is sent. An ophthalmologist reviews the case and sends back a
prescription, or asks for a physical examination.

Research prototype. It is not a medical device. The photo rules, the computer suggestion and the diagnosis and
prescription rules need review by a licensed ophthalmologist before any clinical use.

## The two users

| Login | Screens |
|---|---|
| `remotedoctor` | Create Patient, Patient Intake, Queue, Patient list |
| `doctor` (ophthalmologist) | Patient queue with status, one case with its photos, final diagnosis and prescription, Patient list |

A case is `New` until it is answered, then `Prescribed` or `Call for exam`.

## What is where

| Folder | What |
|---|---|
| `web/` | The web app: plain HTML, CSS and JavaScript. `web/step2/` holds the eye finder and the photo rules |
| `server/`, `api/` | The backend (`/api`): sign-in, patients, cases, photo files |
| `db/schema.sql` | The database (PostgreSQL, schema `tele`) |
| `pipeline/`, `training/`, `results/` | The photo check in Python, the model training code and its results |
| `excel/` | The five clinical sheets. The app does not open them; see below |

Data files the app reads: `web/data/diagnosis-rules.json` (complaints to possible diagnoses, and the Rx and advice
phrases), `web/data/phrases.json` (quick phrases), `pipeline/rules_config.json` (photo check thresholds).
`web/ai/eye-check-1.onnx` is a third-party open-source picture model (ConvNeXt-Tiny) used for the photo suggestion;
its training data and accuracy are not documented.

### The Excel sheets

The app reads the JSON copies in `web/data/`, so editing a sheet changes nothing on the site until the JSON is updated.
`DDX.xlsx` and the three word-list sheets match those copies. The prescriptions and advice for 13 diagnoses in
`diagnosis-rules.json` do **not** come from `RX.xlsx`, which holds one test row. An ophthalmologist must check them.

No patient data and no image dataset is kept in this repository. To train or test the model, put the SLID images in
`datasets/` (git ignores that folder). SLID comes from https://github.com/xumingyu-hub/SLID and states no licence.

## Run it on a computer

Needs Node 20 or newer and a PostgreSQL database.

    npm ci
    export DATABASE_URL=postgresql://user@localhost:5432/tele
    export APP_SECRET=any-long-random-text
    DOCTOR_PASSWORD=... REMOTE_PASSWORD=... npm run db:setup     # once: tables and the two users
    npm run build
    npm start                                                    # http://localhost:3000

The camera works only on `localhost` or over HTTPS.

## Deploy (Vercel)

The live site is https://teleopthamalogy-service.vercel.app. Every push to `main` deploys it.

`vercel.json` builds `dist/` and serves `api/index.js`. Set `DATABASE_URL` (a pooled connection string) and
`APP_SECRET` in the Vercel project. Run `npm run db:setup` once against the same database.

Three times a day Vercel calls `/api/health`, which reads the database, so that a free database that would
otherwise be paused after a quiet week stays awake. This makes pausing unlikely but does not guarantee it.

## Security notes

- Passwords are stored as scrypt hashes. Five wrong tries lock a login for a minute.
- The sign-in is a cookie that JavaScript cannot read, valid for 12 hours.
- A remote doctor sees only their own patients and cases.
- Of an Aadhaar number only the last four digits and a keyed hash are stored.
- A case can be answered once.

## Tests

The tests use a scratch database and delete its `tele` schema first.

    TEST_DATABASE_URL=postgresql://user@localhost:5432/tele_test npm test
