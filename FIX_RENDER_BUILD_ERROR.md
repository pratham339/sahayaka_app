# ⚠️ **FIX RENDER BUILD ERROR**

## Problem
```
npm error path /opt/render/project/src/package.json
npm error errno -2
npm error enoent Could not read package.json
```

**Why?** Render is looking in the wrong folder. It should look in `backend/` folder.

---

## ✅ **Solution: Set Root Directory**

### **Step 1: Go to Render Dashboard**
1. Visit: https://dashboard.render.com
2. Click on your service: **sahayak-backend**

### **Step 2: Go to Settings**
1. Click: **"Settings"** tab (top menu)
2. Scroll down to find: **"Root Directory"**

### **Step 3: Set Root Directory**
- **Current (Wrong)**: `src` or empty
- **Change to (Correct)**: `backend`

### **Step 4: Save and Redeploy**
1. Click: **"Save"** button
2. Render will auto-trigger a new build
3. Wait 3-5 minutes for redeployment
4. Should show green **"Live"** when done

---

## 📸 **Visual Steps**

```
Render Dashboard
    ↓
Select: sahayak-backend service
    ↓
Click: Settings tab
    ↓
Find: Root Directory field
    ↓
Change from: [blank or "src"]
Change to:   [backend]
    ↓
Click: Save
    ↓
Auto-redeploy starts (3-5 min)
    ↓
Shows green "Live" ✅
```

---

## 🔍 **Alternative: If You Don't See Root Directory**

Try this method instead:

### **Method B: Edit Start Command**

1. Go to: **Settings** in Render
2. Find: **"Start Command"**
3. Change from: `npm start`
4. Change to: `cd backend && npm start`
5. Click: **"Save"**
6. Redeploy

---

## 🚀 **After Fix**

Once the build succeeds:
- You'll see: **"Build successful"** in logs
- Green **"Live"** indicator appears
- Backend is now running!
- Copy the URL

---

## ❓ **Why Did This Happen?**

Your project structure is:
```
SahayakApp/
├── backend/          ← Render needs to know to go here
│   ├── package.json
│   └── server.js
├── frontend/
└── (other files)
```

But Render was looking in the root folder for `package.json`. Setting **Root Directory** to `backend` tells Render: "Go into the backend folder first, then run npm install".

---

## ✅ **Quick Checklist**

- [ ] Go to Render dashboard
- [ ] Select your backend service
- [ ] Click Settings
- [ ] Find "Root Directory"
- [ ] Set it to: `backend`
- [ ] Click Save
- [ ] Wait for redeployment (3-5 min)
- [ ] Verify green "Live" indicator

---

## 🎯 **Expected Outcome**

After fix, you should see in logs:
```
==> Running build command 'npm install'...
(installing packages...)
added XX packages in X.XXs

==> Build successful ✅
==> Service is live
```

---

## 📝 **Your Current .env.example Already Has**

Good news! Your `.env.example` file already has all the values filled in:

✅ GEMINI_API_KEY
✅ JWT_SECRET
✅ FRONTEND_URL
✅ DATABASE_URL (NeonDB configured!)
✅ All other variables

So no need to add them manually. The build just needs to find the package.json first.

---

## 🚀 **Next Steps**

1. **Fix Root Directory to `backend`** (this step)
2. Wait for redeployment (3-5 minutes)
3. Verify green "Live" appears
4. Copy the Render URL
5. Continue with Vercel deployment

---

**Fix this now and your backend will deploy successfully! 💪**
