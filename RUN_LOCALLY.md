# 🚀 Run DC Bauservice Locally

## Prerequisites
- Python 3.8+ installed
- Node.js 16+ installed
- MongoDB (either local or MongoDB Atlas account)

---

## 🔧 Backend Setup (FastAPI)

### 1. Create Environment File
Navigate to `backend` folder and create a file named `.env`:

```env
# For quick testing, use MongoDB Atlas free tier (recommended)
MONGO_URL=mongodb+srv://username:password@cluster.mongodb.net/?retryWrites=true&w=majority
DB_NAME=dcbauservice
CORS_ORIGINS=http://localhost:3000,http://localhost:3001,http://127.0.0.1:3000
```

**Getting MongoDB Atlas (Free):**
1. Go to https://cloud.mongodb.com
2. Sign up for free
3. Create a free cluster
4. Get your connection string
5. Replace `username:password` in the MONGO_URL above

### 2. Install Python Dependencies
```bash
cd backend
pip install -r requirements.txt
```

### 3. Run Backend Server
```bash
uvicorn server:app --reload --host 0.0.0.0 --port 8000
```

✅ Backend will run at: **http://localhost:8000**
✅ API docs available at: **http://localhost:8000/docs**

---

## 🎨 Frontend Setup

You have 2 options:

### Option A: View Static HTML Website (DC Bauservice Main Site)

**Easiest way - Just open in browser:**
1. Navigate to `frontend/public/`
2. Right-click `index.html` → "Open with" → Choose your browser

**Or use a simple server:**
```bash
cd frontend/public
npx http-server -p 3001
```

Then visit: **http://localhost:3001**

---

### Option B: Run React Development App

### 1. Create Frontend Environment File
Create `frontend/.env` file:

```env
REACT_APP_BACKEND_URL=http://localhost:8000
```

### 2. Install Dependencies
```bash
cd frontend
npm install
# or
yarn install
```

### 3. Run React Dev Server
```bash
npm start
# or
yarn start
```

✅ Frontend will run at: **http://localhost:3000**

---

## 🎯 Quick Test

### Test Backend:
1. Open http://localhost:8000/docs
2. Try the `/api/` endpoint - should return `{"message": "Hello World"}`

### Test Frontend:
1. Open http://localhost:3000 (React app)
2. Check browser console - should see "Hello World" from API call

### View Main Website:
1. Open `frontend/public/index.html` in your browser
2. This is your DC Bauservice website (German construction company site)

---

## 📂 What's What:

- **`frontend/src/App.js`** - React development app (connects to backend API)
- **`frontend/public/index.html`** - Main DC Bauservice website (static HTML)
- **`backend/server.py`** - FastAPI backend with MongoDB

---

## 🐛 Troubleshooting

### Backend won't start:
- Make sure MongoDB connection string is correct in `.env`
- Check if port 8000 is already in use

### Frontend won't connect to backend:
- Make sure backend is running on port 8000
- Check CORS_ORIGINS in backend `.env` includes your frontend URL
- Check `REACT_APP_BACKEND_URL` in frontend `.env`

### Static HTML pages look broken:
- Open them through a web server, not just double-clicking the file
- Use: `npx http-server -p 3001` in the `frontend/public` folder

---

## 🎉 Next Steps

Once everything works locally:
1. Test all pages and features
2. Make any changes you need
3. Ready to deploy? Let me know and I'll help you deploy to Railway, Vercel, or another platform!


