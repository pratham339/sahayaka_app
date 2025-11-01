# Architecture & Deployment Diagram

## 📊 System Architecture After Deployment

```
┌─────────────────────────────────────────────────────────────────┐
│                      USER'S BROWSER                             │
└────────────────────────────┬────────────────────────────────────┘
                             │
                    ┌────────┴────────┐
                    │                 │
        ┌───────────▼──────────┐  ┌──▼──────────────────┐
        │ Vercel (Frontend)    │  │ Static Assets       │
        │ sahayakapp.vercel.app│  │ (.html, .css, .js)  │
        │                      │  │                     │
        │ • index.html         │  │ Served via:         │
        │ • login pages        │  │ • CDN (Global)      │
        │ • dashboard          │  │ • 99.9% Uptime      │
        └──────────┬───────────┘  │ • Auto-scaling      │
                   │              │ • Zero-cost (free)  │
                   │              └─────────────────────┘
                   │
                   │ HTTPS API Calls
                   │ (fetch/axios)
                   │
        ┌──────────▼──────────────────────────────┐
        │ Render (Backend)                        │
        │ sahayak-backend.onrender.com            │
        │                                         │
        │ ┌───────────────────────────────────┐  │
        │ │ Express.js Server (Node.js)       │  │
        │ │ • REST API endpoints              │  │
        │ │ • JWT Authentication              │  │
        │ │ • File uploads                    │  │
        │ │ • Business logic                  │  │
        │ └────────┬────────────────┬─────────┘  │
        │          │                │             │
        │    ┌─────▼──────┐  ┌─────▼──────┐    │
        │    │ GEMINI API │  │ File System│    │
        │    │ (AI Content)   │ (uploads)   │    │
        │    └────────────┘  └────────────┘    │
        └──────────────────────────────────────┘
```

---

## 🔄 Request Flow

### Example: Teacher Login

```
1. User enters credentials in browser
   ↓
2. Browser (Vercel) sends POST to backend
   POST https://sahayak-backend.onrender.com/api/auth/teacher-login
   ↓
3. Backend processes login
   • Validates credentials
   • Checks database
   • Generates JWT token
   ↓
4. Backend returns JWT token
   ↓
5. Browser stores token (localStorage/cookie)
   ↓
6. Subsequent requests include JWT token
   Authorization: Bearer <TOKEN>
   ↓
7. Backend verifies token on protected routes
   ↓
8. User accesses dashboard
```

---

## 📁 File Structure After Deployment

```
GitHub Repository (SahayakApp)
│
├── backend/                    [Deployed to Render]
│   ├── server.js              (Main entry point)
│   ├── Procfile               (← NEW - Tells Render how to start)
│   ├── .env.example           (← NEW - Environment template)
│   ├── package.json           (← MODIFIED - Added build script)
│   ├── controllers/           (Business logic)
│   ├── routes/                (API endpoints)
│   ├── middleware/            (Auth, logging, etc.)
│   └── uploads/               (File storage)
│
├── frontend/                  [Deployed to Vercel]
│   ├── public/                (Served to users)
│   │   ├── index.html        (← Main entry point)
│   │   └── style.css
│   │
│   ├── src/
│   │   ├── pages/            (HTML pages)
│   │   ├── scripts/          (JavaScript files)
│   │   └── components/       (Reusable components)
│   │
│   ├── vercel.json           (← NEW - Vercel config)
│   ├── .env.example          (← NEW - Environment template)
│   └── package.json          (← MODIFIED - Added scripts)
│
├── DEPLOYMENT_GUIDE.md       (← NEW - Complete guide)
├── CHANGES_SUMMARY.md        (← NEW - What changed)
├── QUICK_START.md            (← NEW - Fast deployment)
└── README.md                 (← Your project docs)
```

---

## 🔐 Environment Variables Flow

```
┌─────────────────────────────────────────┐
│ Render Dashboard → Environment Variables│
├─────────────────────────────────────────┤
│ NODE_ENV=production                     │
│ PORT=3000                               │
│ GEMINI_API_KEY=your_key                 │
│ JWT_SECRET=your_secret                  │
│ FRONTEND_URL=vercel.app                 │
└────────────────┬────────────────────────┘
                 │ Injected at startup
                 │
        ┌────────▼────────┐
        │ Backend Server  │
        │ (Uses env vars) │
        └─────────────────┘


┌─────────────────────────────────────────┐
│ Vercel Dashboard → Environment Variables│
├─────────────────────────────────────────┤
│ VITE_BACKEND_URL=onrender.com           │
└────────────────┬────────────────────────┘
                 │ Injected at build
                 │
        ┌────────▼────────┐
        │ Frontend Build  │
        │ (Uses env vars) │
        └─────────────────┘
```

---

## 🚀 Deployment Process

### Backend (Render)
```
GitHub Push
    ↓
Render detects changes
    ↓
Build: npm install
    ↓
Start: npm start (via Procfile)
    ↓
Environment variables injected
    ↓
Server starts on assigned port
    ↓
Users access: https://sahayak-backend.onrender.com
```

### Frontend (Vercel)
```
GitHub Push
    ↓
Vercel detects changes
    ↓
Build: Static file serving (no build step)
    ↓
Environment variables injected
    ↓
Deploy to global CDN
    ↓
Users access: https://sahayakapp.vercel.app
```

---

## 🔗 Communication Flow

```
┌──────────────────────────────────────────────────────────┐
│                    USER BROWSER                          │
│                                                          │
│ localStorage: { token: "jwt_token_here" }              │
└────────┬─────────────────────────────────────────────────┘
         │
         │ API Request + JWT Token
         │ (HTTPS - Secure)
         │
    ┌────▼──────────────────────────┐
    │ Render Backend                 │
    │ CORS Origin: vercel.app        │
    │ Accepts requests from Vercel   │
    │                                │
    │ Routes:                        │
    │ /api/auth - Authentication    │
    │ /api/content - Content gen    │
    │ /api/syllabus - Syllabus mgmt │
    └────┬──────────────────────────┘
         │
         │ JSON Response
         │ (HTTPS - Secure)
         │
         └─► Back to Browser
             (Render, Display, etc.)
```

---

## 💾 Data & File Storage

```
┌─────────────────────────────────────┐
│ Backend Server (Render)             │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ File System (Ephemeral)         │ │ [Files may be lost on redeploy]
│ │ uploads/ folder                 │ │
│ │ • Student submissions           │ │
│ │ • Teacher resources             │ │
│ └─────────────────────────────────┘ │
│                                     │
│ Note: Use persistent storage for   │
│       production (S3, etc.)        │
└─────────────────────────────────────┘
```

---

## 📊 Deployment Timeline

```
Time    Action              Status              Notes
──────  ─────────────────   ──────────────────  ──────────────
0:00    Start deployment    🔄 In Progress     
0:01    Backend build       🔄 Building         npm install
0:02    Backend deploy      🟢 Active           Ready to serve
0:03    Frontend build      🔄 Building         Copying files
0:04    Frontend deploy     🟢 Active           CDN distributed
0:05    Test endpoints      ✅ Verified         API working
0:10    Monitor logs        👀 Monitoring       Check errors
```

---

## 🎯 Request Path Example

### Teacher trying to generate content:

```
1. Teacher @ https://sahayakapp.vercel.app
   Clicks "Generate Content" button
   ↓
2. Frontend JavaScript:
   const API = 'https://sahayak-backend.onrender.com';
   fetch(API + '/api/content/generate', {
       method: 'POST',
       headers: { 'Authorization': 'Bearer token' },
       body: JSON.stringify(data)
   })
   ↓
3. Render receives request:
   POST /api/content/generate
   From: vercel.app (allowed by CORS)
   ↓
4. Backend processes:
   • Verifies JWT token
   • Validates input
   • Calls GEMINI_API_KEY
   • Generates content
   ↓
5. Response sent back:
   200 OK { content: "..." }
   ↓
6. Browser displays result
```

---

## 🔧 Configuration Files Overview

### `Procfile` (Render)
```
web: node server.js
├─ Tells Render this is a web service
├─ Command to start: node server.js
└─ Auto-restarts if it crashes
```

### `vercel.json` (Vercel)
```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
├─ All requests go to index.html (SPA routing)
├─ Makes client-side routing work
└─ Prevents 404 errors for page navigation
```

### `.env` files
```
Backend .env           Frontend .env
├─ GEMINI_API_KEY     ├─ VITE_BACKEND_URL
├─ JWT_SECRET         └─ (Other config)
├─ NODE_ENV
└─ FRONTEND_URL
```

---

## ✅ Verification Checklist

After deployment, verify:

```
□ Frontend loads at Vercel URL
□ Backend responds to requests
□ CORS allows cross-origin requests
□ JWT authentication works
□ File uploads save correctly
□ API endpoints return correct data
□ No errors in Render logs
□ No errors in browser console
□ Performance is acceptable
□ Security headers are set
```

---

## 🚨 Common Error Scenarios

```
❌ CORS Error
   └─ Root Cause: FRONTEND_URL doesn't match Vercel URL
   └─ Solution: Update FRONTEND_URL in Render env vars

❌ 404 on pages
   └─ Root Cause: vercel.json not in frontend root
   └─ Solution: Ensure vercel.json exists

❌ API Returns 500
   └─ Root Cause: Backend error
   └─ Solution: Check Render logs for details

❌ JWT fails
   └─ Root Cause: JWT_SECRET mismatch
   └─ Solution: Update secret in Render env vars

❌ Infinite loading
   └─ Root Cause: Backend not responding
   └─ Solution: Check if Render service is running (might be sleeping on free plan)
```

---

## 📈 Scaling & Future

```
Current Setup (Development/Small)
├─ Render Free: 1 instance (sleeps after 15 min inactivity)
└─ Vercel Free: Static hosting (plenty of bandwidth)

For Production/Scale Up:
├─ Render Paid: Always-on instances, better performance
├─ Database: Add MongoDB/PostgreSQL
├─ File Storage: S3 for uploads
├─ Caching: Redis for performance
└─ Monitoring: Sentry for error tracking
```

---

*Diagram Created: November 1, 2025*  
*Architecture Version: 1.0 - Vercel + Render*
