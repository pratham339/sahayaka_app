# ⚡ **QUICK REFERENCE - Render Environment Variables**

## 📋 **Copy These Exactly**

### Variable 1
```
Name:  NODE_ENV
Value: production
```

### Variable 2
```
Name:  PORT
Value: 3000
```

### Variable 3
```
Name:  GEMINI_API_KEY
Value: [Get from https://aistudio.google.com/apikey]
```

### Variable 4
```
Name:  JWT_SECRET
Value: [Generate: openssl rand -hex 32]
```

### Variable 5
```
Name:  FRONTEND_URL
Value: https://sahayakapp.vercel.app
```

### Variable 6
```
Name:  MAX_FILE_SIZE
Value: 10485760
```

### Variable 7
```
Name:  UPLOAD_DIR
Value: uploads
```

---

## 🔑 **Get Your Keys NOW**

### Get GEMINI_API_KEY (2 min)
1. Visit: https://aistudio.google.com/apikey
2. Click: "Create API key in new project"
3. Copy the key
4. Paste into Render

### Get JWT_SECRET (1 min)
Open PowerShell and paste:
```powershell
openssl rand -hex 32
```
Copy the result and paste into Render

---

## ✅ **Checklist**

- [ ] NODE_ENV added
- [ ] PORT added
- [ ] GEMINI_API_KEY added
- [ ] JWT_SECRET added
- [ ] FRONTEND_URL added
- [ ] MAX_FILE_SIZE added
- [ ] UPLOAD_DIR added
- [ ] Click "Create Web Service"
- [ ] Wait for deployment
- [ ] Copy Render URL

---

## 🚀 **That's It!**

Fill these 7 variables, click deploy, and your backend is live!
