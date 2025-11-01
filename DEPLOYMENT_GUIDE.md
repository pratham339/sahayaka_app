# Deployment Guide - SahayakApp to Vercel & Render

## Overview
This document outlines the step-by-step process to deploy the SahayakApp:
- **Frontend**: Deployed to Vercel (static hosting)
- **Backend**: Deployed to Render (Node.js server)

---

## Changes Made to the Project

### 1. Backend Configuration Files

#### File: `backend/.env.example`
- **Purpose**: Template for environment variables on Render
- **New Fields Added**:
  - `FRONTEND_URL`: URL of frontend deployed on Vercel (for CORS)
  - `NODE_ENV`: Set to 'production' on Render
  - `GEMINI_API_KEY`: Your Google Generative AI key
  - `JWT_SECRET`: Secret key for JWT authentication

#### File: `backend/Procfile`
- **Content**: `web: node server.js`
- **Purpose**: Tells Render how to start the Node.js application

#### File: `backend/package.json` - Modified
- **Changes**:
  - Added `"build": "echo \"No build needed for Node.js backend\""` to scripts
  - Ensures compatibility with Render's build system

#### File: `backend/server.js` - Modified
**Key Changes**:
1. **CORS Configuration**: Added CORS support for separate frontend domain
   ```javascript
   const corsOptions = {
       origin: process.env.FRONTEND_URL || 'http://localhost:3001',
       methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
       credentials: true,
       optionsSuccessStatus: 200
   };
   ```

2. **Production vs Development**: Frontend static files only served in development
   ```javascript
   if (process.env.NODE_ENV !== 'production') {
       app.use(express.static(path.join(__dirname, '..', 'frontend', 'src')));
       app.use(express.static(path.join(__dirname, '..', 'frontend', 'public')));
   }
   ```

3. **Root Route**: Changed to return JSON message in production
   ```javascript
   app.get('/', (req, res) => {
       res.json({ message: 'Backend API is running. Frontend is deployed separately on Vercel.' });
   });
   ```

4. **Page Routes**: Conditional serving based on environment

#### File: `backend/.gitignore` - Created
- Ensures `.env` files and sensitive data are not committed to git

---

### 2. Frontend Configuration Files

#### File: `frontend/vercel.json` - Created
**Purpose**: Configuration for Vercel deployment
- **Key Settings**:
  - Static file serving from `public` and `src` directories
  - Rewrite rules for SPA (Single Page Application) routing
  - Cache-Control headers for optimal performance
  - Environment variable configuration for backend URL

#### File: `frontend/package.json` - Modified
- **Changes**:
  - Added proper project metadata
  - Updated scripts for static file serving
  - Added `dev` script with `http-server` for local testing

#### File: `frontend/.env.example` - Created
- **Purpose**: Template for frontend environment variables
- **Key Variables**:
  - `VITE_BACKEND_URL`: Backend API URL (Render URL in production)
  - API endpoint configurations

#### File: `frontend/.gitignore` - Created
- Prevents sensitive files from being committed

---

## Step-by-Step Deployment Instructions

### Prerequisites
- GitHub account with the project repository
- Vercel account (vercel.com)
- Render account (render.com)
- Environment variables ready (API keys, JWT secret, etc.)

---

## Part 1: Backend Deployment to Render

### Step 1: Prepare Your Backend

1. Ensure all files are committed to git:
   ```bash
   cd backend
   git add .
   git commit -m "Prepare backend for Render deployment"
   ```

2. Create `.env` file from `.env.example`:
   ```bash
   cp .env.example .env
   ```

3. Fill in the required environment variables in `.env`:
   - `GEMINI_API_KEY`: Your API key from Google AI Studio
   - `JWT_SECRET`: Create a strong random string (e.g., using `openssl rand -hex 32`)
   - `FRONTEND_URL`: Will be your Vercel URL (e.g., `https://sahayakapp.vercel.app`)
   - `PORT`: Leave as 3000 (Render will assign a port)

### Step 2: Push to GitHub

1. Make sure your backend code is pushed to your GitHub repository:
   ```bash
   git push origin main
   ```

### Step 3: Create Render Web Service

1. Go to https://dashboard.render.com
2. Click **"New +"** and select **"Web Service"**
3. Connect your GitHub repository
4. Select the repository `SahayakApp`
5. Fill in the configuration:
   - **Name**: `sahayak-backend` (or your preferred name)
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: Select appropriate plan (Free tier available)

6. Add Environment Variables:
   Click **"Advanced"** and add:
   - `NODE_ENV`: `production`
   - `GEMINI_API_KEY`: Your API key
   - `JWT_SECRET`: Your secret key
   - `FRONTEND_URL`: Your Vercel URL (add later after frontend deployment)
   - `PORT`: `3000`

7. Click **"Create Web Service"**
8. Render will start building and deploying your backend
9. Once deployed, you'll get a URL like: `https://sahayak-backend.onrender.com`

**Save this URL** - you'll need it for the frontend

### Step 4: Verify Backend

- Visit your backend URL to see the message: `"Backend API is running. Frontend is deployed separately on Vercel."`
- Test an API endpoint: `https://sahayak-backend.onrender.com/api/auth/verify` (this should work if CORS is configured)

---

## Part 2: Frontend Deployment to Vercel

### Step 1: Prepare Your Frontend

1. Ensure all files are committed to git:
   ```bash
   cd frontend
   git add .
   git commit -m "Prepare frontend for Vercel deployment"
   ```

2. Create `.env` file from `.env.example`:
   ```bash
   cp .env.example .env
   ```

3. Update the backend URL in `.env`:
   ```
   VITE_BACKEND_URL=https://sahayak-backend.onrender.com
   ```
   (Use the URL from Part 1, Step 4)

### Step 2: Update Frontend Scripts

The frontend scripts in the HTML files should make API calls to the backend. Ensure they use the environment variable or direct URL.

Example in your JavaScript files:
```javascript
const BACKEND_URL = process.env.VITE_BACKEND_URL || 'http://localhost:3000';

fetch(`${BACKEND_URL}/api/auth/login`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(loginData)
});
```

### Step 3: Push to GitHub

```bash
git push origin main
```

### Step 4: Deploy to Vercel

#### Option A: Using Vercel CLI (Recommended)

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. In the frontend directory, run:
   ```bash
   vercel
   ```

3. Follow the prompts:
   - Link to existing project or create new
   - Choose repository
   - Accept default settings

#### Option B: Using Vercel Dashboard (Easier)

1. Go to https://vercel.com/dashboard
2. Click **"Add New..."** → **"Project"**
3. Select the GitHub repository containing SahayakApp
4. Configure the project:
   - **Framework**: `Other` (since it's static HTML)
   - **Root Directory**: `frontend`
   - **Build Command**: Leave empty (static files)
   - **Output Directory**: `.`

5. Add Environment Variables:
   - Click **"Environment Variables"**
   - Add `VITE_BACKEND_URL` = your Render backend URL
   - Add `REACT_APP_BACKEND_URL` = your Render backend URL

6. Click **"Deploy"**

### Step 5: Verify Frontend

- Visit your Vercel URL (e.g., `https://sahayakapp.vercel.app`)
- Check that pages load correctly
- Verify API calls are reaching the backend

**Save your Vercel URL**

---

## Part 3: Link Backend and Frontend

### Update Backend CORS

1. Go back to Render dashboard
2. Edit your backend web service
3. Update environment variables:
   - `FRONTEND_URL`: Your Vercel URL (e.g., `https://sahayakapp.vercel.app`)

4. Redeploy the backend

### Test Cross-Origin Requests

From your browser console on the Vercel frontend:
```javascript
fetch('https://sahayak-backend.onrender.com/api/auth/verify', {
    method: 'GET',
    headers: {
        'Authorization': 'Bearer YOUR_JWT_TOKEN',
        'Content-Type': 'application/json'
    }
})
.then(res => res.json())
.then(data => console.log(data));
```

---

## Common Issues & Solutions

### Issue 1: CORS Errors
**Solution**: 
- Verify `FRONTEND_URL` environment variable is set correctly on Render
- Check that `origin` in server.js CORS configuration matches your Vercel URL

### Issue 2: Backend Returns 404 for API Endpoints
**Solution**:
- Ensure all route files are properly imported in `server.js`
- Check that API endpoint paths match the frontend requests

### Issue 3: Vercel Shows 404 for All Pages
**Solution**:
- Ensure `vercel.json` has proper rewrite rules
- Check that index.html exists in `frontend/public/`

### Issue 4: Uploads Directory Missing on Render
**Solution**:
- Create an `uploads/` directory in backend
- Git doesn't track empty directories - add a `.gitkeep` file:
  ```bash
  touch backend/uploads/.gitkeep
  git add backend/uploads/.gitkeep
  ```

### Issue 5: Environment Variables Not Loading
**Solution**:
- For Render: Make sure to add variables in "Advanced" section of Web Service settings
- For Vercel: Add variables in Project Settings → Environment Variables
- Redeploy after adding/changing environment variables

---

## Environment Variables Checklist

### Backend (Render) - `.env` file or Render dashboard:
- ✅ `NODE_ENV=production`
- ✅ `PORT=3000`
- ✅ `GEMINI_API_KEY=your_actual_key`
- ✅ `JWT_SECRET=your_random_secret`
- ✅ `FRONTEND_URL=https://your-vercel-url.vercel.app`

### Frontend (Vercel) - `.env` file or Vercel dashboard:
- ✅ `VITE_BACKEND_URL=https://your-render-backend.onrender.com`

---

## Useful Commands

### Local Testing Before Deployment

**Backend**:
```bash
cd backend
npm install
npm run dev        # Uses nodemon for development
# or
npm start         # For production testing
```

**Frontend** (serve static files):
```bash
cd frontend
npx http-server -p 3001
# Then visit: http://localhost:3001
```

### Debugging on Deployed Services

**Render Logs**:
- Dashboard → Select your web service → "Logs" tab
- Shows real-time logs of your backend

**Vercel Analytics**:
- Dashboard → Select your project → "Analytics" tab
- Shows deployment history and errors

---

## Security Best Practices

1. **Never commit `.env` files to git** - Use `.env.example` templates
2. **Rotate JWT_SECRET regularly** - Update in Render environment variables
3. **Use strong JWT secrets** - At least 32 characters
4. **Enable HTTPS** - Both Vercel and Render provide free HTTPS
5. **Validate CORS origins** - Only allow your frontend domain
6. **API Key Protection** - Keep GEMINI_API_KEY secret
7. **Monitor logs** - Regularly check Render and Vercel logs for errors

---

## Summary of Files Created/Modified

### Created Files:
1. `backend/.env.example` - Environment variables template
2. `backend/Procfile` - Render startup configuration
3. `backend/.gitignore` - Git ignore rules for backend
4. `frontend/vercel.json` - Vercel deployment configuration
5. `frontend/.env.example` - Frontend environment template
6. `frontend/.gitignore` - Git ignore rules for frontend
7. `DEPLOYMENT_GUIDE.md` - This file

### Modified Files:
1. `backend/package.json` - Added build script
2. `backend/server.js` - Added CORS, environment-based routing
3. `frontend/package.json` - Enhanced project metadata and scripts

---

## Next Steps

1. ✅ Review all configuration files
2. ✅ Push changes to GitHub
3. ✅ Deploy backend to Render
4. ✅ Deploy frontend to Vercel
5. ✅ Test all API endpoints
6. ✅ Monitor logs for errors
7. ✅ Celebrate! 🎉

---

## Support & Resources

- **Render Docs**: https://render.com/docs
- **Vercel Docs**: https://vercel.com/docs
- **Express.js Docs**: https://expressjs.com/
- **Node.js Best Practices**: https://nodejs.org/en/docs/guides/

---

*Last Updated: November 1, 2025*
*Version: 1.0*
