# Double A.G Innovation Management Platform

This repository contains the Node.js application. The website is served from `public/index.html`; the README is documentation only and is not the website entry point.

## Deploy on Render (recommended)

1. Extract this ZIP file.
2. Create a **new, empty GitHub repository** for this deployment package.
3. Upload the **contents of the `double-ag-platform` folder** to the repository root. The root must contain `package.json`, `render.yaml`, `src/` and `public/`.
4. In Render, choose **New → Blueprint**, connect that GitHub repository, and allow Render to read `render.yaml`.
5. Render will create the Node web service, configure the environment and mount persistent storage at `/var/data`.
6. When deployment finishes, open the Render service URL. It should show the Double A.G sign-in page, not this README.

The included Render configuration uses a Starter web service and a 1 GB persistent disk because this application stores its SQLite database on disk. A persistent disk and paid service may incur hosting charges. Check Render's current pricing before confirming deployment.

## Important: GitHub Pages is not the application host

Do **not** enable GitHub Pages for this repository. GitHub Pages publishes static files and cannot run this application's Express/Node.js API or SQLite database. Keep GitHub as the source-code repository and let Render run the application.

## Local run

Requirements: Node.js 20 or newer.

```bash
npm install
cp .env.example .env
npm start
```

Open `http://localhost:3000`.

On Windows, copy `.env.example` to `.env` manually if `cp` is unavailable.

## Demo accounts

The demo accounts are created only when `ALLOW_DEMO_SEED=true` and the database has no users. They are for demonstration only:

| Role | Email | Password |
|---|---|---|
| Administrator | admin@doubleag.local | AdminDemo!2026 |
| Screening officer | screening@doubleag.local | ScreenDemo!2026 |
| Evaluator | evaluator@doubleag.local | EvaluatorDemo!2026 |
| Panel member | panel@doubleag.local | PanelDemo!2026 |
| Consultant | consultant@doubleag.local | ConsultDemo!2026 |
| Applicant | applicant@doubleag.local | ApplicantDemo!2026 |

Change or disable demo seeding before using real or confidential information. Do not reuse demo passwords for real accounts.

## Health check

Render checks `GET /api/health`. A healthy response is `{ "ok": true }`.

## Current scope and production caution

This is a development baseline for demonstration and testing, not a certified production system. Before handling real applicant or institutional data, add and independently test production-grade account recovery/MFA, secure session handling, file upload controls and malware scanning, backup/restore procedures, access governance, data-retention rules, monitoring, and a security review. Restrict access while testing and do not enter real personal or confidential information.
