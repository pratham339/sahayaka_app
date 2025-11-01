# 🔍 **RENDER DEPLOYMENT FAILED - DIAGNOSTIC GUIDE**

## 🚨 Problem

```
==> Build successful 🎉
==> Deploying...
==> Exited with status 1
```

**Translation**: Build worked, but the app crashed when trying to start.

---

## 🔎 **Common Causes**

### 1. **Missing Environment Variables**
The app starts but crashes because required env vars are missing.

**Solution**:
- Check all environment variables are set in Render
- Required variables:
  - ✅ `NODE_ENV`
  - ✅ `PORT`
  - ✅ `GEMINI_API_KEY`
  - ✅ `JWT_SECRET`
  - ✅ `FRONTEND_URL`
  - ✅ `DATABASE_URL` (if DB is used)

### 2. **Database Connection Failed**
If your app uses a database, it can't connect.

**Check**: Is `DATABASE_URL` correct in Render?

### 3. **Port Already in Use**
Another process is using port 3000.

**Solution**: Render should assign a port, not hardcode it. Check `server.js`:

```javascript
const PORT = process.env.PORT || 3000;  // ✅ Good
// NOT: const PORT = 3000;             // ❌ Bad
```

### 4. **Module/File Not Found**
Another import error not caught in build.

**Check**: Look at Render logs for error message

### 5. **Connection Error**
Can't connect to external service (API, database, etc.)

---

## 🔧 **How to Debug - Check Render Logs**

### **Step 1: Go to Render Dashboard**
Visit: https://dashboard.render.com

### **Step 2: Select Your Service**
Click: "sahayak-backend"

### **Step 3: View Logs**
1. Click: **"Logs"** tab (or scroll down)
2. Look for error messages
3. Common errors you might see:
   - `Cannot find module...`
   - `Error: connect ECONNREFUSED` (database)
   - `TypeError: Cannot read property...`
   - `SyntaxError`

### **Step 4: Copy the Error**
Read the actual error message in the logs

---

## ✅ **Immediate Checks**

### **Check 1: Environment Variables**

Go to Render dashboard → Settings → Environment Variables

Verify these are set:
```
NODE_ENV=production
PORT=3000
GEMINI_API_KEY=[has value]
JWT_SECRET=[has value]
FRONTEND_URL=https://sahayakapp.vercel.app
```

If any are missing → Add them → Save → Redeploy

### **Check 2: Database URL**

If using database:
```
DATABASE_URL=postgresql://...
```

Is it set correctly? Test by:
1. Copying the URL
2. Checking it's not expired
3. Verifying credentials are correct

### **Check 3: Port Configuration**

Check your `backend/server.js`:

```javascript
const PORT = process.env.PORT || 3000;  // ✅ Good - uses env var

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

**If it's hardcoded** (bad):
```javascript
const PORT = 3000;  // ❌ Bad - ignores env var
```

---

## 🎯 **Step-by-Step Fix**

### **Step 1: Check the Logs**

1. Go to: https://dashboard.render.com
2. Select: sahayak-backend
3. Click: **"Logs"** tab
4. **Scroll to the bottom** to see the actual error
5. Look for lines that say:
   - `Error:`
   - `TypeError:`
   - `Cannot find module`
   - `ECONNREFUSED`

**Write down the error message** - this tells you what's wrong

### **Step 2: Fix Based on Error**

- **"Cannot find module"**: Check if there are more case-sensitivity issues
- **"Cannot read property"**: Check environment variables
- **"ECONNREFUSED"**: Database connection issue
- **"SyntaxError"**: Code syntax error

### **Step 3: Make Required Changes**

Once you know the error:
1. Fix it locally on your computer
2. Test it locally: `npm start`
3. Commit: `git add . && git commit -m "Fix: [error]"`
4. Push: `git push origin main`
5. Redeploy on Render

### **Step 4: Redeploy**

1. Go to Render dashboard
2. Click: "Redeploy latest commit"
3. Wait 3-5 minutes
4. Check if green "Live" appears

---

## 📋 **Troubleshooting Checklist**

- [ ] All environment variables are set in Render
- [ ] `NODE_ENV` = `production`
- [ ] `GEMINI_API_KEY` has a value (not placeholder)
- [ ] `JWT_SECRET` has a value (not placeholder)
- [ ] `PORT` uses `process.env.PORT || 3000` in server.js
- [ ] No hardcoded database URLs
- [ ] No other import/require errors
- [ ] No syntax errors in JavaScript

---

## 🆘 **What to Do Next**

### **Immediate Action:**

1. **Open Render Logs**: https://dashboard.render.com
2. **Select service**: sahayak-backend
3. **Click Logs tab**
4. **Read the error message at the bottom**
5. **Reply with the error message**

Once I see the actual error, I can provide exact fix!

---

## 💡 **Common Solutions**

### **If Error is "Cannot find module":**
- Another file has wrong case sensitivity
- Need to scan all imports for case issues

### **If Error is "Cannot read property of undefined":**
- Missing environment variable
- Add the missing var to Render settings

### **If Error is "ECONNREFUSED":**
- Database not connected
- Check DATABASE_URL is correct

### **If Error is about API key:**
- GEMINI_API_KEY is missing or invalid
- Generate new key from Google AI Studio

---

## 🎯 **Current Status**

```
✅ Build succeeded
✅ Code is correct
❌ App crashed on startup
⏳ Need to check logs for error message
```

---

## 🚀 **Next Step**

**READ THE RENDER LOGS AND TELL ME THE ERROR MESSAGE**

This will immediately tell us what to fix!

1. Go to: https://dashboard.render.com
2. Click: sahayak-backend
3. Click: Logs
4. Find the error (usually red text)
5. Copy it and share

---

*With the actual error message, we can fix it immediately! 💪*
