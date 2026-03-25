# NutriTrack Web App — Deployment Guide

Converted from Tkinter desktop app to FastAPI web app.
Access from **any browser on any device** — PC, phone, tablet.

---

## 📁 Project Structure

```
nutrition_web_app/
├── app.py              ← FastAPI backend (all nutrition logic + API)
├── requirements.txt    ← Python dependencies
├── templates/
│   └── index.html      ← Full web frontend
└── nutrition_data.json ← Auto-created when you first save a log
```

---

## 🖥 Run Locally

```bash
# 1. Install dependencies
pip install fastapi uvicorn

# 2. Navigate to the folder
cd nutrition_web_app

# 3. Run the app
uvicorn app:app --reload

# 4. Open browser → http://localhost:8000
# Bonus: Interactive API docs → http://localhost:8000/docs
```

---

## ☁️ Deploy to the Cloud (Free Options)

### Option A — Render.com (Recommended, free forever)

1. Push to GitHub, then connect on https://render.com
2. Set:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn app:app --host 0.0.0.0 --port $PORT`
3. Deploy — live at `https://your-app.onrender.com`

### Option B — Railway.app

1. Go to https://railway.app → "New Project" → Deploy from GitHub
2. Add start command: `uvicorn app:app --host 0.0.0.0 --port $PORT`
3. Live in ~2 minutes

### Option C — PythonAnywhere

1. Upload files, install deps in a virtualenv
2. Configure WSGI to use `uvicorn` or use the ASGI runner

---

## 🔗 API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Web UI |
| GET | `/api/foods` | All food names |
| GET | `/api/goals` | All health goals |
| POST | `/api/calculate` | Analyse meals |
| GET | `/api/history` | Past 30 logs |
| GET | `/api/food/{name}` | Food nutrient profile |
| GET | `/docs` | Auto-generated Swagger UI |

---

## ✨ Features

✅ 110+ foods with full nutrient data  
✅ 21 health goals (Hair, Brain, Gut x6, Liver, etc.)  
✅ Nutrient progress bars with % completion  
✅ Goal completion ring  
✅ Food suggestions for low nutrients  
✅ Meal ideas per goal  
✅ 30-day history log  
✅ Works on phone, tablet, PC  
✅ FastAPI auto-docs at `/docs`  
"# NutriTrack_APP" 
"# NutriTracker_APP" 
"# NutriTracker_APP" 
"# NutriTracker_APP" 
