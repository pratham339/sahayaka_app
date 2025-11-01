# Quick Start - Deploy in 10 Steps

## ⚡ Fast Track Deployment Guide

### Prerequisites
- GitHub account with SahayakApp repository
- Vercel account (free at vercel.com)
- Render account (free at render.com)
- API keys ready:
  - Google Gemini API key
  - JWT secret (generate: `openssl rand -hex 32`)

---

## 🔥 10 Steps to Production

### Step 1: Generate JWT Secret
```bash
openssl rand -hex 32
# Copy the output - you'll need this
```

### Step 2: Push to GitHub
```bash
cd c:\Users\Garvita\Downloads\Software_Final\SahayakApp
git add .
git commit -m "Deploy configuration ready"
git push origin main
```

### Step 3: Deploy Backend to Render

1. Go to https://dashboard.render.com
2. Click **New → Web Service**
3. Connect GitHub repository `SahayakApp`
4. Fill in:
   - **Name**: `sahayak-backend`
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`

5. Click **Advanced** and add env vars:
   ```
   NODE_ENV = production
   GEMINI_API_KEY = your_api_key
   JWT_SECRET = your_generated_secret
   FRONTEND_URL = https://sahayakapp.vercel.app
   PORT = 3000
   ```

6. Click **Create Web Service**
7. Wait for deployment (3-5 minutes)
8. **Copy the URL** (e.g., `https://sahayak-backend.onrender.com`)

### Step 4: Update Frontend .env
```bash
cd frontend
# Create .env file
cat > .env << EOF
VITE_BACKEND_URL=https://sahayak-backend.onrender.com
EOF
```

### Step 5: Commit Frontend Changes
```bash
cd ..
git add frontend/.env
git commit -m "Add frontend environment variables"
git push origin main
```

### Step 6: Deploy Frontend to Vercel

1. Go to https://vercel.com/dashboard
2. Click **Add New → Project**
3. Select GitHub repository `SahayakApp`
4. In settings:
   - **Root Directory**: `frontend`
   - **Framework**: Select `Other`

5. Click **Advanced → Environment Variables**
6. Add:
   ```
   VITE_BACKEND_URL = https://sahayak-backend.onrender.com
   ```

7. Click **Deploy**
8. Wait for deployment (2-3 minutes)
9. **Copy the URL** (e.g., `https://sahayakapp.vercel.app`)

### Step 7: Update Backend CORS

1. Go to Render dashboard
2. Select your `sahayak-backend` service
3. Click **Environment** tab
4. Update `FRONTEND_URL`:
   ```
   FRONTEND_URL = https://sahayakapp.vercel.app
   ```
5. Click **Save** - auto-deploys in seconds

### Step 8: Test Login Page
1. Visit your frontend URL: `https://sahayakapp.vercel.app`
2. Click **Log In as Teacher**
3. Try to log in (should connect to backend)

### Step 9: Verify API Connection
In browser console:
```javascript
fetch('https://sahayak-backend.onrender.com/api/auth/verify', {
    headers: { 'Content-Type': 'application/json' }
})
.then(r => r.json())
.then(d => console.log(d))
```

### Step 10: Monitor & Debug
- **Backend logs**: https://dashboard.render.com → Select service → Logs
- **Frontend errors**: https://vercel.com/dashboard → Select project → Analytics

---

## 🎉 You're Done!

Your app is now live:
- **Frontend**: `https://sahayakapp.vercel.app`
- **Backend API**: `https://sahayak-backend.onrender.com/api`

---

## 🚨 Common Issues - Quick Fixes

| Issue | Fix |
|-------|-----|
| **CORS Error** | Update `FRONTEND_URL` in Render and redeploy |
| **404 on pages** | Verify `vercel.json` exists in frontend root |
| **API returns 500** | Check Render logs for detailed error |
| **Can't login** | Verify JWT_SECRET is set and same on backend |
| **Blank page** | Check browser console for JS errors |

---

## 📱 Testing Checklist

- [ ] Frontend loads at Vercel URL
- [ ] Login page displays correctly
- [ ] Can navigate between pages
- [ ] API calls reach backend (check Network tab in DevTools)
- [ ] Backend logs show incoming requests
- [ ] Authentication works (JWT tokens issued)
- [ ] File uploads work (if applicable)

---

## 🔄 Future Deployments

### Making Changes:
1. Edit code locally
2. Test locally
3. Push to GitHub: `git push origin main`
4. Services auto-redeploy in minutes

### Environment Variable Updates:
- Render: Dashboard → Environment → Save (auto-redeploys)
- Vercel: Settings → Environment Variables → Save (manually redeploy)

---

## 📚 Detailed Documentation

For complete setup details and troubleshooting, see:
- `DEPLOYMENT_GUIDE.md` - Full step-by-step guide
- `CHANGES_SUMMARY.md` - All configuration changes made

---

## 💰 Costs (As of Nov 2025)

| Service | Free Tier | Limits |
|---------|-----------|--------|
| **Render** | Yes | 1 free instance, sleeps after 15 min inactivity |
| **Vercel** | Yes | Unlimited deployments, good performance |
| **Total** | **Free** | Great for development & demos |

---

## ✨ Pro Tips

1. **Better uptime**: Upgrade Render to paid plan to prevent sleep timeouts
2. **Custom domain**: Both Vercel & Render support custom domains
3. **CI/CD**: Both auto-deploy on git push - no manual steps needed
4. **Monitoring**: Set up alerts in both dashboards for production issues

---

**Last Updated**: November 1, 2025  
**Estimated Deployment Time**: 15-20 minutes  
**Difficulty Level**: Beginner-friendly ⭐⭐
