# 🔐 GitHub Authentication Setup Guide

## Problem
Authentication failed when pushing to GitHub. This is because GitHub no longer accepts password authentication for HTTPS pushes.

## Solution: Use Personal Access Token (PAT)

### Step 1: Create a Personal Access Token on GitHub

1. Go to: https://github.com/settings/tokens
2. Click **"Generate new token"** → **"Generate new token (classic)"**
3. Give it a name: `Deploy Token` or similar
4. Select scopes:
   - ✅ `repo` (Full control of private repositories)
   - ✅ `write:repo_hook` (Write access to repo hooks)
5. Click **"Generate token"**
6. **Copy the token** (you won't see it again!)

### Step 2: Configure Git to Use the Token

Replace `YOUR_TOKEN` with the token you just created:

```bash
# Option A: Set it for this repository only
cd C:\Users\Garvita\Downloads\Software_Final\SahayakApp
git remote set-url origin https://YOUR_TOKEN@github.com/pratham339/SAHAYAKAPP.git

# Then push
git push -u origin HEAD:main
```

### Step 3: Or Use Git Credential Manager (Easier)

1. Install Git Credential Manager: https://github.com/git-ecosystem/git-credential-manager
2. Or if already installed, just run:
```bash
git push -u origin HEAD:main
```
3. A GitHub login window will appear
4. Click "Authorize" and it will handle authentication automatically

## Alternative: Push via GitHub Web UI

If you prefer not to use command line:
1. Go to: https://github.com/pratham339/SAHAYAKAPP
2. Click **"Upload files"** button
3. Drag and drop your files
4. Commit directly through the web interface

## Current Status

✅ All code is committed locally (not pushed yet)
✅ Remote is set to your GitHub repo
⏳ Just need authentication to complete the push

## Files Ready to Push

- 17 configuration and documentation files
- 3 code modifications (server.js, package.json)
- All deployment guides (8 documents)

## Next Steps

Choose one method above and authenticate, then the code will be pushed to:
https://github.com/pratham339/SAHAYAKAPP

---

**Need Help?** Follow the GitHub PAT method (Step 1-2) - it's the most reliable.
