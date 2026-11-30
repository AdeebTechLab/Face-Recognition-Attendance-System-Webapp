# Production Deployment Guide (MongoDB Atlas + Render + Vercel)

AttendX deploys as three connected parts, in this order:

1. **MongoDB Atlas** — the database (students, attendance, logs)
2. **Render** — the FastAPI backend (Docker)
3. **Vercel** — the Next.js frontend

Each part produces a value the next part needs, so follow the phases in order. The backend code reads every connection detail from environment variables — no database address, password, or key is stored in the code.

> **Critical:** student face photos and trained model files (`.pkl`) are stored as **files on the backend disk**, not in MongoDB. On a host without a persistent disk they are **deleted on every redeploy or restart**. Production must use a paid Render plan with a Persistent Disk (Phase 2) and must pass the restart test (Phase 4) before real student data is uploaded.

---

## Phase 1 — MongoDB Atlas (database)

1. Sign in to MongoDB Atlas and create or open the cluster (a paid tier such as M10 is recommended for production).
2. **Security → Database Access → Add New Database User**
   - Authentication method: Password
   - Username: e.g. `attendx-admin`
   - Password: autogenerate or set a strong password; store it in a password vault. Never share it in chat, email, or screenshots.
   - **Database User Privileges → Add Specific Privilege:** Role = `readWrite`, **Database = `attendx`**, Collection = leave blank (grants all collections in that database).
   - If **Restrict Access to Specific Clusters** is on: tick **Select all current Clusters**, then **Done**.
   - Temporary User: **Off**. Click **Add User** and confirm the user appears in the list.
3. **Security → Network Access → Add IP Address → Allow access from anywhere** (`0.0.0.0/0`), and confirm it becomes Active. (Render services do not have a fixed outbound IP.)
4. **Cluster → Connect → Connect your application → Drivers → Python → PyMongo (Synchronous)**. Note the connection string:

   ```
   mongodb+srv://<user>:<password>@<cluster-host>/
   ```

   The username and password go **before** the `@` sign. This full string, with the real password, is the `MONGODB_URL` used in Phase 2.

## Phase 2 — Render (backend)

1. Push the repository to GitHub.
2. **New → Web Service** → connect the repository, branch `main`.
3. Settings:
   - **Language:** Docker
   - **Root Directory:** `backend`
   - **Dockerfile Path:** `./Dockerfile`
   - **Docker Build Context Directory:** `.`
   - **Docker Command:** leave empty
   - **Instance type:** a **paid** plan (Starter or higher). Free instances sleep and cannot attach a persistent disk.
4. **Persistent Disk:** add a disk with **Mount Path** `/var/data/biometrics` (5 GB is enough to start; it can be enlarged later).
5. **Environment variables:**

   | Variable | Value |
   | --- | --- |
   | `MONGODB_URL` | The Atlas connection string from Phase 1, with the real password |
   | `MONGODB_DB_NAME` | `attendx` |
   | `BACKEND_API_KEY` | A fresh random secret, e.g. `python -c "import secrets; print(secrets.token_hex(32))"`. Store it in a password vault — the identical value is needed on Vercel in Phase 3 |
   | `BIOMETRIC_STORAGE_DIR` | `/var/data/biometrics` |
   | `CORS_ORIGINS` | Set in Phase 3, after the frontend URL exists |

   Do **not** set `DATABASE_URL` — it belonged to the old SQL setup and is no longer used.
6. Create the service and watch the build. `dlib` is installed from the prebuilt `dlib-bin` wheel, so the pip step finishes quickly (no source compilation). Success = status **Live**.
7. Verify: open `https://<your-backend>.onrender.com/health` → expect `{"status":"healthy"}`.

## Phase 3 — Vercel (frontend)

1. **Add New → Project** → import the same repository.
2. Configure before deploying:
   - **Root Directory:** `frontend`
   - Framework preset: Next.js (auto-detected)
   - **Environment variables:**
     - `PYTHON_BACKEND_URL`: the Render backend URL from Phase 2, with **no trailing slash** (e.g. `https://attendx-backend.onrender.com`)
     - `BACKEND_API_KEY`: the **exact same** value as on Render (it stays server-side; the browser only talks to the Next.js `/api/proxy` route)
3. Deploy and note the production URL (e.g. `https://<project>.vercel.app`). HTTPS is mandatory — browsers only allow webcam access (`getUserMedia`) on HTTPS or localhost.
4. **Close the loop:** back on Render → backend service → **Environment** → set `CORS_ORIGINS` to the exact Vercel production URL (no trailing slash) → **Save Changes**. The backend redeploys; with the persistent disk attached, no data is lost.

## Phase 4 — Verification (all must pass before real use)

1. `https://<your-backend>.onrender.com/health` returns `{"status":"healthy"}`.
2. The Vercel URL opens on desktop and on a phone; the dashboard loads with no backend error, and the mobile menu works.
3. Register **one test student** and capture **10 face photos**. The Dataset page shows 10 photos for that student.
4. **Train** the model — training completes with no dataset validation error.
5. Mark attendance via **Live Recognition**; the record appears in Attendance History, and marking the same student again the same day is rejected as a duplicate.
6. In Atlas → **Browse Collections**, the `attendx` database exists with collections such as `students`, `attendance_records`, `model_versions`, and `system_logs`.
7. **Restart test (do not skip):** on Render, restart the backend service (Manual Deploy → Restart Service, or redeploy). After it is Live again, confirm the test student still shows 10 photos and Live Recognition still works **without retraining**. This proves the persistent disk is holding the files.
8. Only after step 7 passes: add real student data.

## Local Development

1. **Backend** (needs a local MongoDB on port 27017, or set `MONGODB_URL` to an Atlas string):

   ```bash
   cd backend
   pip install -r requirements.txt
   uvicorn main:app --host 0.0.0.0 --port 8000 --reload
   ```

2. **Frontend**:

   ```bash
   cd frontend
   cp .env.example .env.local
   npm install
   npm run dev
   ```

3. Open http://localhost:3000 (localhost is allowed to use the webcam without HTTPS).

## Notes

- **Secrets:** never commit passwords or keys, and never paste them into chats, tickets, or screenshots. If a password or key is ever exposed, rotate it: new password in Atlas + update `MONGODB_URL` on Render, or a new `BACKEND_API_KEY` on **both** Render and Vercel.
- **Free plans** are fine for a short personal test only: the backend sleeps (~50 s first request) and uploaded photos/models do not survive restarts.
- When asking for help with a build or startup failure, share only the **last 20 lines** of the log plus the final status line — and check first that no line contains a password or key.
