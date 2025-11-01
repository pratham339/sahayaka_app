# 🔧 **RENDER - Environment Variables Setup**

## What You're Seeing

You're on the Render dashboard setting up environment variables for your backend. Here's exactly what to fill in:

---

## ✅ **Environment Variables to Add**

### **Variable 1: NODE_ENV**
```
Name:  NODE_ENV
Value: production
```

### **Variable 2: PORT**
```
Name:  PORT
Value: 3000
```

### **Variable 3: GEMINI_API_KEY**
```
Name:  GEMINI_API_KEY
Value: [YOUR_ACTUAL_API_KEY]
```
**Where to get this:**
1. Go to: https://aistudio.google.com/apikey
2. Click "Create API key"
3. Copy the key
4. Paste it here

### **Variable 4: JWT_SECRET**
```
Name:  JWT_SECRET
Value: [YOUR_GENERATED_SECRET]
```
**How to generate:**
Open PowerShell and run:
```
openssl rand -hex 32
```
Example output: `a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6`

### **Variable 5: FRONTEND_URL**
```
Name:  FRONTEND_URL
Value: https://sahayakapp.vercel.app
```
**Note:** You'll get the Vercel URL after deploying frontend. For now use this placeholder.

### **Variable 6: MAX_FILE_SIZE**
```
Name:  MAX_FILE_SIZE
Value: 10485760
```

### **Variable 7: UPLOAD_DIR**
```
Name:  UPLOAD_DIR
Value: uploads
```

---

## 🎯 **Step-by-Step: How to Add Each Variable**

### **Step 1: Click "Add Environment Variable"**
- Look for the **"+ Add Environment Variable"** button (shown in green in your screenshot)
- Click it

### **Step 2: Fill in NAME field**
- First box: Enter the variable name (e.g., `NODE_ENV`)

### **Step 3: Fill in VALUE field**
- Second box (on the right): Enter the value (e.g., `production`)

### **Step 4: Repeat**
- Click the button again for the next variable
- Repeat for all 7 variables

### **Step 5: Save**
- After adding all variables, look for a **"Save"** or **"Create Web Service"** button
- Click it to save

---

## 📋 **Complete List to Copy-Paste**

Here's all variables you need (copy them one by one):

| # | Name | Value |
|---|------|-------|
| 1 | `NODE_ENV` | `production` |
| 2 | `PORT` | `3000` |
| 3 | `GEMINI_API_KEY` | `[Get from Google AI Studio]` |
| 4 | `JWT_SECRET` | `[Generate with openssl]` |
| 5 | `FRONTEND_URL` | `https://sahayakapp.vercel.app` |
| 6 | `MAX_FILE_SIZE` | `10485760` |
| 7 | `UPLOAD_DIR` | `uploads` |

---

## 🔑 **Getting Your API Keys**

### **GEMINI_API_KEY:**

1. Visit: https://aistudio.google.com/apikey
2. If not signed in, sign in with Google
3. Click: **"Create API key"**
4. A modal will appear with your key
5. Click: **"Copy"** (copy button)
6. Paste into Render: `NODE_ENV` field

### **JWT_SECRET (Generate Locally):**

Open PowerShell on your computer:
```powershell
openssl rand -hex 32
```

You'll get something like:
```
a1b2c3d4e5f6a7b8c9d0e1f2g3h4i5j6k7l8m9n0o1p2q3r4s5t6u7v8w9x0
```

Copy this whole thing and paste it into the `JWT_SECRET` field in Render.

---

## 📸 **Visual Guide**

In the Render dashboard where you see "Environment Variables":

```
┌─────────────────────────────────────────┐
│ Environment Variables                   │
├─────────────────────────────────────────┤
│                                         │
│ [NAME_OF_VARIABLE]  [value]             │
│                                         │
│ + Add Environment Variable              │ ← Click this
│                                         │
│ Name_Of_Variable    value               │
│ NODE_ENV            production          │
│ PORT                3000                │
│ GEMINI_API_KEY      your_key_here      │
│ JWT_SECRET          your_secret_here   │
│ FRONTEND_URL        vercel_url_here    │
│ MAX_FILE_SIZE       10485760            │
│ UPLOAD_DIR          uploads             │
│                                         │
└─────────────────────────────────────────┘
```

---

## ✅ **Checklist - Before Clicking Deploy**

Make sure you have:

- [ ] `NODE_ENV` = `production`
- [ ] `PORT` = `3000`
- [ ] `GEMINI_API_KEY` = Actual API key from Google
- [ ] `JWT_SECRET` = Generated secret (random hex)
- [ ] `FRONTEND_URL` = `https://sahayakapp.vercel.app`
- [ ] `MAX_FILE_SIZE` = `10485760`
- [ ] `UPLOAD_DIR` = `uploads`

Once all 7 are filled, click **"Create Web Service"** or **"Deploy"**

---

## 🚨 **Important Notes**

⚠️ **DO NOT:**
- Share your GEMINI_API_KEY with anyone
- Share your JWT_SECRET with anyone
- Commit these values to git (they're stored in Render, not git)

✅ **DO:**
- Keep GEMINI_API_KEY safe
- Use a unique JWT_SECRET
- Only update FRONTEND_URL after Vercel deployment

---

## 🎯 **After Adding All Variables**

1. Look for blue/green **"Create Web Service"** button
2. Click it
3. Render will start building (3-5 minutes)
4. You'll see a green **"Live"** indicator when done
5. Copy the URL shown (e.g., `https://sahayak-backend.onrender.com`)

---

## 📝 **Example Filled Form**

Here's what it will look like when filled:

```
NODE_ENV              production
PORT                  3000
GEMINI_API_KEY        AIzaSyC_xyz123abc456def789ghi0jkl
JWT_SECRET            a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6
FRONTEND_URL          https://sahayakapp.vercel.app
MAX_FILE_SIZE         10485760
UPLOAD_DIR            uploads
```

---

## ❓ **Questions?**

- **Where is GEMINI_API_KEY?** → https://aistudio.google.com/apikey
- **How to generate JWT_SECRET?** → Run `openssl rand -hex 32`
- **When to add FRONTEND_URL?** → After deploying to Vercel
- **What if I mess up?** → You can edit variables later

---

## ✨ **Next Steps**

1. ✅ Fill in all 7 environment variables
2. ✅ Click **"Create Web Service"** 
3. ✅ Wait for deployment (3-5 minutes)
4. ✅ Copy the Render URL
5. ✅ Then deploy Frontend to Vercel

**You're almost there! Just add the variables and deploy! 🚀**
