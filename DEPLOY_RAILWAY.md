# Deploying DocuMind on Railway

Backend on Railway, frontend on Vercel. Railway services, all from the `emmankhattak/docu-mind` repo:

| Service | Root directory | Start command |
|---|---|---|
| pgvector (database) | template | template default |
| Redis | Railway Redis | default |
| docu-mind (API) | `/documind/backend` | leave empty (Dockerfile CMD) |
| docu-mind-worker | `/documind/backend` | `celery -A app.tasks.celery_app worker --loglevel=info --concurrency=1` |

## 1. Use a pgvector database, not stock Postgres

Railway's normal Postgres doesn't ship the pgvector extension, so `CREATE EXTENSION vector` fails on it.
Add one with **+ Create → Template → pgvector**. Once everything works you can delete the old Postgres service to save credit.

## 2. Variables

Add every database/redis value with **Variables → New Variable → Add Reference** and pick the service from the list.
Don't type `${{...}}` by hand: the service name is case sensitive and a wrong name silently gives an empty value.

**docu-mind (API)**
```
DATABASE_URL = ${{pgvector.DATABASE_URL}}
REDIS_URL    = ${{Redis.REDIS_URL}}
JWT_SECRET   = <long random string>
GROQ_API_KEY = <your key>
CORS_ORIGINS = https://docu-mind-xi.vercel.app
```

**docu-mind-worker**
```
DATABASE_URL = ${{pgvector.DATABASE_URL}}
REDIS_URL    = ${{Redis.REDIS_URL}}
```

**Vercel project (frontend)**, under Settings → Environment Variables:
```
NEXT_PUBLIC_API_URL = https://<api-domain>.up.railway.app
```
No trailing slash. Next.js bakes this in at build time, so redeploy on Vercel after setting it.
Two Vercel projects point at this repo (docu-mind and docu-mind-ltgz). Keep one, and put its URL in CORS_ORIGINS. Comma-separate if you keep both.

Generate a public domain for the API under **Settings → Networking**. The worker doesn't need one.
Delete the `docu-mind-frontend` service on Railway since Vercel already hosts the frontend. It only burns credit.

## 3. Press Deploy

Variable and settings edits on Railway are *staged*. A bar appears at the top of the canvas ("Apply changes" / "Deploy"). Until you press it, running containers don't get the new values.

## 4. Check it worked

- Worker deploy logs end with `celery@... ready.`
- `https://<api-domain>/health` returns `{"status":"ok"}`
- Upload a PDF; worker logs show `Task ingest_pdf[...] succeeded`

## Notes

- Uploaded PDFs are stored in Postgres (`documents.pdf_data`), so the API and worker don't need a shared disk and uploads survive redeploys. Anything uploaded before this change has to be re-uploaded.
- The backend image installs CPU-only torch. The default torch wheel brings ~3 GB of CUDA libraries and goes over the 4 GB image limit on Trial/Free plans.
- Worker concurrency is 1 so only one copy of the embedding model sits in RAM.
