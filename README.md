# 🌿 MindBridge — Fully Integrated Full Stack App

Frontend + Backend are **already connected**. Just add your API key and run.

---

## 📁 How Integration Works

```
mindbridge-fullstack/
│
├── server.js          ← Backend (Express) — serves BOTH API + frontend
├── public/
│   └── index.html     ← Frontend — served automatically by server.js
├── routes/            ← API endpoints called by index.html
├── db/                ← SQLite database (auto-created on first run)
├── .env               ← ADD YOUR API KEY HERE
├── start.sh           ← One-click start (Mac/Linux)
└── start.bat          ← One-click start (Windows)
```

The frontend calls the backend like this:
- fetch('/api/chat') → routes/chat.js
- fetch('/api/mood') → routes/mood.js  
- fetch('/api/auth/login') → routes/auth.js
- Any other URL → serves public/index.html

---

## 🚀 Setup in 3 Steps

### Step 1 — Open in VS Code
Unzip → File → Open Folder → select mindbridge-fullstack

### Step 2 — Add your API key
Open .env file and replace:
  ANTHROPIC_API_KEY=your_anthropic_api_key_here
Get your key from: https://console.anthropic.com

### Step 3 — Run in terminal (Ctrl+` to open terminal)
  npm install
  npm run dev

Open browser → http://localhost:5000

---

## ✅ Frontend ↔ Backend Connection Map

| Page in Browser       | API Called           | Data Saved To         |
|-----------------------|---------------------|-----------------------|
| Register/Login        | /api/auth           | users table           |
| AI Chat window        | /api/chat           | chat_sessions + msgs  |
| Mood check-in         | /api/mood           | mood_logs table       |
| Journal editor        | /api/journal        | journal_entries table |
| Dashboard             | /api/dashboard      | All tables            |
| Resources page        | /api/resources      | resources table       |

---

## 🔧 Common Issues

Port 5000 in use (macOS): Change PORT=3000 in .env
npm not found: Install Node.js from https://nodejs.org
AI not working: Check ANTHROPIC_API_KEY in .env is correct
