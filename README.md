# Smart Market Dashboard

This is a simple stock dashboard project built with **React** (frontend) and **Express** (backend).  
The idea was to create a clean, modern interface that shows a few stock cards (AAPL, TSLA, AMZN) along with a small chart component. The backend runs on port **5000**, and the frontend runs on **3000**.

---

## 🚀 What Works

- ✅ Express backend running successfully at `http://localhost:5000`
- ✅ React client builds and compiles without errors
- ✅ File structure organized into `/server` and `/client` folders
- ✅ Ready for deployment on any basic hosting or local environment

---

## ⚙️ Tech Stack

**Frontend**
- React 18  
- React Scripts  
- Basic functional components (Header, StockCard, Chart, etc.)

**Backend**
- Node.js / Express  
- CORS enabled for frontend-backend communication  

---

## 🧩 Current Status

The backend works fine, and the frontend compiles — but at the moment the UI doesn’t render as expected.  
The goal is to fix the frontend rendering so that it displays:
- A green header that says *“Smart Market Dashboard”*
- 3 stock cards (AAPL, TSLA, AMZN)
- A placeholder mini chart

---

## 💡 Notes

This project is a work in progress — mainly for learning, debugging, and improving how React and Express connect.  
If you’re cloning this repo, just run:

```bash
# Backend
cd server
npm install
npm start

# Frontend
cd ../client
npm install
npm start
