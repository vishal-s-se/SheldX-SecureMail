# SheldX-SecureMail

SecureMail Guard is a local prototype for reviewing suspicious email. It combines a Gmail read-only integration with message risk scoring and a separate machine learning training pipeline. The original project uses the name ShieldX.

## Explore the project

- [PhishGuard](phishguard/) contains the FastAPI app, Gmail integration, risk scoring, templates and static assets.
- [Detection engine](detection_engine/) contains rules for phishing, spam and fake job signals.
- [Email classifier](email_ml_project/) contains the TF-IDF and Multinomial Naive Bayes training and prediction scripts.
- [Landing page](Landing/index.html) can be opened directly in a browser.
- [Flutter starter](App/shieldx/) contains the initial Dart entry point and package manifest.

## Local setup

Use Python 3.12 and PowerShell from the repository root.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

For model training, supply your own authorized, labeled email CSV files with subject, body and label columns in `email_ml_project/Data/multi csv/dataset3/`. Check label mappings and class balance before training. The repository excludes inbox data and serialized models.

```powershell
Set-Location email_ml_project
New-Item -ItemType Directory -Force Model
python train.py
Set-Location ..
```

For the Gmail demo, enable the Gmail API in your own Google Cloud project. Configure a web OAuth client with redirect URI `http://localhost:8000/auth/callback`. Store its JSON locally as `phishguard/credentials.json` and use a dedicated test account.

```powershell
Set-Location phishguard
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

Open [localhost:8000](http://localhost:8000). This prototype stores a token on disk and uses local HTTP for OAuth. Keep it on localhost for single-user testing. Never commit credentials, tokens or private email. Treat risk scores as prompts for review.

## Project credit

Portfolio source snapshot from [Vinayakamoorthi-tech/ShieldX](https://github.com/Vinayakamoorthi-tech/ShieldX). Original Git history credits Vinayakamoorthi AV. This separate copy omits credentials, datasets, cached files, generated platform scaffolding and model binaries.
