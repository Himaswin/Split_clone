# Split_clone
This is app building project

🧱 Full-Stack Blueprint: Splitwise-like App (Web + Mobile)
🎨 Frontend (Web UI)

Framework: React + TypeScript

State Management: Redux Toolkit or Zustand

Routing: React Router

Styling: Tailwind CSS or Material UI

HTTP Client: Axios or Fetch

Build Tool: Vite (fast) or Create React App (simple)

✅ This will be your main app — runs in browser and can be wrapped for mobile later.

⚙️ Backend (API Server)

Framework: Django + Django REST Framework (DRF)

Language: Python

Auth: JWT or Session Authentication

Database: PostgreSQL (for relational data like users, expenses, groups)

ORM: Django ORM

Deployment: Render / Railway / AWS EC2

DRF exposes your app’s data as REST APIs for React frontend and mobile wrapper.

🧠 Architecture
Frontend (React + TypeScript)
   ↕ (REST API)
Backend (Django + DRF)
   ↕
Database (PostgreSQL)

☁️ Hosting
Component	Service
Frontend	Vercel / Netlify
Backend	Render / Railway / AWS
Database	ElephantSQL / Supabase / Render
📱 Mobile App Options

You’ll wrap your React+TypeScript web app into a native shell:

✅ Option 1: Capacitor (Recommended)

Wrap existing web app into Android & iOS apps

Access native features (camera, notifications, etc.)

Publish to Play Store and App Store

✅ Option 2: React Native + WebView

Use a minimal React Native shell with a WebView

Load your hosted React+TS app

⚡ Option 3: PWA

Add manifest + service worker

Users can install the app on mobile without stores

🧱 Folder Structure Example
project-root/
│
├── backend/
│   ├── manage.py
│   ├── api/
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── serializers.py
│   │   └── urls.py
│   └── settings.py
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── types/
│   │   ├── services/
│   │   └── App.tsx
│   ├── tsconfig.json
│   └── package.json
│
└── README.md

🚀 Step-by-Step Roadmap
Week	Task
Week 1	Set up Django + DRF + PostgreSQL; define models (User, Expense, Group)
Week 2	Build REST APIs (CRUD for expenses, auth, groups)
Week 3	Set up React + TypeScript project; connect APIs using Axios
Week 4	Build UI pages (Login, Dashboard, Add Expense, Split View)
Week 5	Add authentication + state management
Week 6	Test + deploy backend and frontend (Render + Vercel)
Week 7	Wrap app using Capacitor; test on Android & iOS
Week 8	Polish UI, add native features, publish to stores 🚀
