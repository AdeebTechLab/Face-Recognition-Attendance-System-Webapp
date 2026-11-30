<p align="center">
  <img src="public/icon.png" alt="AttendX Logo" width="100" />
</p>

<h1 align="center">🎓 AttendX — AI-Powered Attendance System</h1>

<p align="center">
  <strong>AI Face Recognition Attendance System with <a href="https://nextjs.org">Next.js</a> + <a href="https://fastapi.tiangolo.com">FastAPI</a></strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js" alt="Next.js 15" />
  <img src="https://img.shields.io/badge/FastAPI-0.115-009688?style=for-the-badge&logo=fastapi" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python" alt="Python 3.10" />
  <img src="https://img.shields.io/badge/MongoDB-8.0-47A248?style=for-the-badge&logo=mongodb" alt="MongoDB" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

## 📖 About

**AttendX** is a complete, production-ready web application that automates attendance tracking using **AI facial recognition**. Teachers create classes, students enroll by capturing their faces once, and the system marks attendance by recognizing faces from a live camera feed — accurate, fast, and contactless.

It is designed for **schools, colleges, and training institutes** that want a modern alternative to paper registers and manual roll calls.

### Key Features

| Feature | Description |
| --- | --- |
| 🤖 Face Recognition | Real-time recognition using `face_recognition` + `dlib` with live webcam feed |
| 🎓 Class & Student Management | Create classes, add students, and upload student photos |
| 📅 Smart Attendance | Mark attendance from live camera or manual entry |
| 📊 Reports & Analytics | Daily attendance reports, per-class stats, and export to **Excel (.xlsx)** and **PDF** |
| 👥 Multi-Role Support | Admin, Teacher, and Student dashboards with role-based access |
| 🔔 Notifications | In-app notifications for attendance updates |
| 📱 Responsive Design | Fully mobile-friendly UI built with Tailwind CSS |
| ☁️ Cloud-Ready | Deployable on **Vercel** (frontend) + **Render** (backend) |

## 🧰 Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | Next.js 15 (App Router), React 19, Tailwind CSS 4, TypeScript |
| **Backend** | FastAPI, PyMongo, MongoDB |
| **AI / Vision** | face_recognition, dlib, OpenCV |
| **Database** | MongoDB (local MongoDB or MongoDB Atlas) |
| **Deployment** | Vercel (frontend), Render (backend) |

## 📁 Project Structure

```
Face-Recognition-Attendance-System-Webapp/
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   ├── security.py
│   ├── vision_engine.py
│   ├── pdf_generator.py
│   ├── excel_generator.py
│   ├── monthly_register.py
│   ├── migrate_sql_to_mongo.py
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── requirements-windows.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   └── lib/
│   ├── public/
│   ├── package.json
│   ├── next.config.ts
│   └── tsconfig.json
├── README.md
├── DEPLOYMENT.md
├── CHANGES.md
└── LICENSE
```

## 🚀 Getting Started (Local)

### Prerequisites
- Node.js 18+ and npm
- Python 3.10+
- MongoDB running locally, **or** a MongoDB Atlas cluster
- Webcam (for face recognition)

### Backend

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload
```

The backend reads its database settings from environment variables:

| Variable | Meaning | Default |
| --- | --- | --- |
| `MONGODB_URL` | MongoDB connection string, e.g. `mongodb+srv://<user>:<password>@<cluster>.mongodb.net/` for Atlas | `mongodb://localhost:27017` |
| `MONGODB_DB_NAME` | Database name | `attendx` |

With no variables set, the backend uses a local MongoDB at `mongodb://localhost:27017` and creates the `attendx` database automatically on first start. (An older SQL database can be copied over once with `backend/migrate_sql_to_mongo.py`.)

> **Windows note:** Use `requirements-windows.txt` for Windows (prebuilt `dlib` wheel). On Linux/macOS, `requirements.txt` installs `dlib-bin`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:3000 to view the application.

## 📖 How to Use

1. **Admin** creates classes and assigns teachers.
2. **Teachers** add students and capture face samples.
3. **Students** check in via the live camera — attendance is marked automatically.
4. **Reports** can be exported to Excel or PDF from the dashboard.

## 🔌 API Overview

| Endpoint | Method | Description |
| --- | --- | --- |
| `/health` | GET | Health check |
| `/auth/login` | POST | Login (returns JWT) |
| `/classes` | GET / POST | List / create classes |
| `/students` | GET / POST | List / create students |
| `/students/{id}/face` | POST | Upload face sample |
| `/attendance/mark` | POST | Mark attendance |
| `/attendance/daily` | GET | Daily attendance |
| `/reports/export` | GET | Export Excel / PDF |

## 🚢 Deployment

See [DEPLOYMENT.md](./DEPLOYMENT.md) for full instructions on deploying to **Vercel** + **Render** with **MongoDB Atlas**.

## 📝 Changelog

See [CHANGES.md](./CHANGES.md) for release notes.

## 👤 Author

**Adeeb Tech Lab**

- GitHub: https://github.com/AdeebTechLab
- Project: https://github.com/AdeebTechLab/Face-Recognition-Attendance-System-Webapp

## 📜 License

This project is licensed under the [MIT License](LICENSE).
