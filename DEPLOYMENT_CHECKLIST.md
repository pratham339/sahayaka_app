# Pre-Deployment Checklist

## ✅ Complete Checklist for SahayakApp Deployment

### 📋 Phase 1: Preparation (Do Before Deploying)

#### Code Review
- [ ] All code changes tested locally
- [ ] No console errors in browser
- [ ] No compilation errors in backend
- [ ] All new files are properly formatted

#### Environment Variables
- [ ] `backend/.env.example` created with all required variables
- [ ] `frontend/.env.example` created with all required variables
- [ ] `.gitignore` files prevent .env from being committed
- [ ] Have these values ready:
  - [ ] GEMINI_API_KEY (from Google AI Studio)
  - [ ] JWT_SECRET (generated: `openssl rand -hex 32`)
  - [ ] Planned Vercel URL (e.g., sahayakapp.vercel.app)
  - [ ] Planned Render URL (will be assigned)

#### Configuration Files
- [ ] `backend/Procfile` exists and contains: `web: node server.js`
- [ ] `frontend/vercel.json` exists with rewrite rules
- [ ] `backend/package.json` has build script
- [ ] `frontend/package.json` has proper scripts
- [ ] No syntax errors in JSON files

#### Git Repository
- [ ] All files committed to git
- [ ] No uncommitted changes: `git status` shows clean
- [ ] Remote is set to GitHub: `git remote -v`
- [ ] Main branch is up to date

#### Documentation
- [ ] `DEPLOYMENT_GUIDE.md` reviewed
- [ ] `QUICK_START.md` available
- [ ] `CHANGES_SUMMARY.md` documents all changes
- [ ] `ARCHITECTURE.md` explains the setup

---

### 🚀 Phase 2: Backend Deployment to Render

#### Pre-Deployment
- [ ] Latest code pushed to GitHub main branch
- [ ] `Procfile` present in backend root
- [ ] `package.json` has correct scripts
- [ ] Node modules listed in `.gitignore`

#### Render Setup
- [ ] Render account created (render.com)
- [ ] GitHub connected to Render
- [ ] Render app name decided: `sahayak-backend`

#### Deployment Process
- [ ] Clicked "New Web Service" on Render
- [ ] Selected correct GitHub repository
- [ ] Build Command: `npm install`
- [ ] Start Command: `npm start`
- [ ] Environment variables set:
  - [ ] `NODE_ENV` = `production`
  - [ ] `PORT` = `3000`
  - [ ] `GEMINI_API_KEY` = your actual key
  - [ ] `JWT_SECRET` = your generated secret
  - [ ] `FRONTEND_URL` = placeholder (update later)

#### Verification
- [ ] Build succeeded (check logs)
- [ ] Service shows "Running" status
- [ ] Deployment URL obtained: `https://sahayak-backend.onrender.com`
- [ ] Root endpoint returns JSON message: `GET https://sahayak-backend.onrender.com/`
- [ ] No errors in Render logs

#### Documentation
- [ ] Backend URL saved: `_______________________________`
- [ ] Render dashboard bookmarked
- [ ] Logs reviewed for any warnings

---

### 🎨 Phase 3: Frontend Deployment to Vercel

#### Pre-Deployment
- [ ] Latest code pushed to GitHub main branch
- [ ] `vercel.json` present in frontend root
- [ ] `package.json` updated with proper metadata
- [ ] `.gitignore` configured properly

#### Vercel Setup
- [ ] Vercel account created (vercel.com)
- [ ] GitHub connected to Vercel
- [ ] Project name decided: `sahayakapp` or similar

#### Deployment Process - Option A (Dashboard)
- [ ] Clicked "Add New Project" on Vercel
- [ ] Selected GitHub repository
- [ ] Root Directory set to: `frontend`
- [ ] Framework selected: `Other` (static files)
- [ ] Build settings:
  - [ ] Build Command: empty or `npm run build`
  - [ ] Output Directory: `.`
- [ ] Environment variables set:
  - [ ] `VITE_BACKEND_URL` = your Render URL

#### OR Deployment Process - Option B (CLI)
- [ ] Vercel CLI installed: `npm install -g vercel`
- [ ] Logged into Vercel: `vercel login`
- [ ] Deployed: `vercel --prod`
- [ ] Confirmed deployment complete

#### Verification
- [ ] Build succeeded (check Vercel logs)
- [ ] Deployment URL obtained: `https://sahayakapp.vercel.app`
- [ ] Frontend loads in browser
- [ ] All pages are accessible
- [ ] No console errors
- [ ] Static assets load correctly (CSS, JS, images)

#### Documentation
- [ ] Frontend URL saved: `_______________________________`
- [ ] Vercel dashboard bookmarked
- [ ] Deployment logs reviewed

---

### 🔗 Phase 4: Connect Services

#### Update Backend CORS
- [ ] Go to Render dashboard
- [ ] Select `sahayak-backend` service
- [ ] Update environment variable:
  - [ ] `FRONTEND_URL` = your Vercel URL (e.g., `https://sahayakapp.vercel.app`)
- [ ] Changes saved
- [ ] Service auto-redeployed

#### Verify Cross-Origin Communication
- [ ] Frontend loads: `https://sahayakapp.vercel.app` ✓
- [ ] Open browser DevTools → Network tab
- [ ] Try to login/make API call
- [ ] Check Network tab for API calls
- [ ] Should see: `https://sahayak-backend.onrender.com/api/...`
- [ ] Status codes are 2xx or 3xx (not 4xx/5xx)
- [ ] CORS headers present in response

#### Test Authentication Flow
- [ ] Visit frontend login page
- [ ] Attempt login with test credentials
- [ ] Check if JWT token is stored (DevTools → Storage)
- [ ] Try accessing protected pages
- [ ] Check Render logs for incoming requests

---

### 🧪 Phase 5: Testing & Verification

#### Frontend Testing
- [ ] Homepage loads correctly
- [ ] All navigation links work
- [ ] Pages are responsive (desktop, tablet, mobile)
- [ ] Images load properly
- [ ] CSS styling applied correctly
- [ ] JavaScript functionality works
- [ ] No 404 errors for static assets

#### Backend Testing
- [ ] Health check: `GET /` returns JSON message
- [ ] API endpoints respond correctly
- [ ] Authentication endpoints work
- [ ] File uploads work (if applicable)
- [ ] No 500 errors in logs
- [ ] Response times are acceptable (< 2 seconds)

#### Integration Testing
- [ ] User can log in successfully
- [ ] JWT token is issued and stored
- [ ] Protected routes are accessible after login
- [ ] Unauthorized access is blocked
- [ ] API calls from frontend reach backend
- [ ] Data is returned correctly

#### Performance Testing
- [ ] Frontend loads in < 3 seconds
- [ ] API responses in < 2 seconds
- [ ] No memory leaks in logs
- [ ] Browser DevTools show no console warnings

#### Security Verification
- [ ] `.env` file is NOT in git repository
- [ ] Sensitive keys NOT in frontend code
- [ ] HTTPS is enforced on both services
- [ ] CORS only allows your domain
- [ ] JWT tokens are properly validated

---

### 🔍 Phase 6: Final Checks

#### Code Quality
- [ ] No console.log() statements left for debugging
- [ ] No commented-out code in production
- [ ] Error handling is proper
- [ ] Error messages don't leak sensitive info

#### Documentation
- [ ] README.md updated with deployment info
- [ ] API documentation is current
- [ ] Deployment guide is comprehensive
- [ ] Quick start guide is clear
- [ ] Team knows how to access dashboards

#### Monitoring Setup
- [ ] Render logs are accessible
- [ ] Vercel analytics page checked
- [ ] Email alerts configured (optional)
- [ ] Team has dashboard access

#### Backup & Recovery
- [ ] Database backups configured (if using DB)
- [ ] Code is backed up on GitHub
- [ ] Environment variable backups stored safely
- [ ] Recovery procedure documented

---

### 📊 Phase 7: Post-Deployment

#### Monitoring
- [ ] Check Render logs for errors (daily for first week)
- [ ] Monitor Vercel deployment status
- [ ] Review API response times
- [ ] Check for CORS issues
- [ ] Monitor file uploads (if applicable)

#### User Testing
- [ ] Share URL with team for testing
- [ ] Collect feedback on performance
- [ ] Note any bugs or issues
- [ ] Create issues for improvements

#### Performance Optimization
- [ ] Optimize images if needed
- [ ] Enable caching for static assets
- [ ] Consider CDN for large files
- [ ] Monitor bandwidth usage

#### Security Audit
- [ ] Review access logs
- [ ] Check for suspicious activity
- [ ] Update security headers if needed
- [ ] Test for common vulnerabilities

---

### 🆘 Troubleshooting Quick Reference

If something goes wrong, check:

```
❌ Frontend doesn't load
   → Check Vercel dashboard → Deployments → see error
   → Check browser console for error messages
   
❌ API calls failing
   → Check Render logs for backend errors
   → Verify FRONTEND_URL in Render env vars
   → Check Network tab in browser for CORS headers
   
❌ Login not working
   → Verify JWT_SECRET is set in Render
   → Check backend logs for auth errors
   → Verify database connection (if using DB)
   
❌ File uploads not working
   → Check if uploads directory exists
   → Verify file size isn't exceeding limits
   → Check backend logs for upload errors
   
❌ Slow performance
   → Check if Render service is sleeping (upgrade plan)
   → Review response times in Render logs
   → Check frontend bundle size
```

---

### 📞 Important URLs to Save

```
Vercel Frontend: https://sahayakapp.vercel.app
Render Backend: https://sahayak-backend.onrender.com

Vercel Dashboard: https://vercel.com/dashboard
Render Dashboard: https://dashboard.render.com

GitHub Repo: https://github.com/YourUsername/SahayakApp
```

---

### 👥 Team Handoff

Share these documents with your team:
- [ ] `DEPLOYMENT_GUIDE.md` - Complete setup guide
- [ ] `QUICK_START.md` - Fast deployment reference
- [ ] `CHANGES_SUMMARY.md` - What changed in the code
- [ ] `ARCHITECTURE.md` - System architecture diagrams
- [ ] This checklist - For ongoing maintenance

---

## ✨ Final Status

When all checkboxes above are checked:

✅ **Frontend is deployed** on Vercel (global CDN)
✅ **Backend is deployed** on Render (Node.js server)
✅ **Services are connected** (CORS configured)
✅ **Authentication works** (JWT tokens)
✅ **Performance is good** (< 3 sec load time)
✅ **Security is solid** (no exposed secrets)
✅ **Everything is monitored** (logs accessible)
✅ **Team is ready** (documentation complete)

## 🎉 Deployment Complete!

Your SahayakApp is now live in production!

---

**Checklist Created**: November 1, 2025
**Version**: 1.0
**Estimated Completion Time**: 30-45 minutes
