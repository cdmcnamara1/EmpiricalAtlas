# Empirical Atlas — GitHub Pages Deployment Guide

## What you have
```
empiricalatlas/
├── index.html          ← Gate page (email + access code)
├── hub.html            ← Atlas directory (auth-protected)
├── canada/
│   └── index.html      ← Canada: An Empirical Atlas
├── bc/
│   └── index.html      ← BC: An Empirical Atlas
├── ab/                 ← Placeholder (future)
├── on/                 ← Placeholder (future)
├── qc/                 ← Placeholder (future)
└── ... (all 12 jurisdictions)
```

---

## Step 1 — Create a GitHub account (if you don't have one)
1. Go to https://github.com
2. Sign up with your email
3. Choose the free plan

---

## Step 2 — Create a new repository
1. Click the **+** icon (top right) → **New repository**
2. Repository name: `empiricalatlas` (or anything you like)
3. Set to **Public** ← required for free GitHub Pages
4. Click **Create repository**

---

## Step 3 — Upload your files
### Option A — Browser upload (easiest, no coding required)
1. In your new repo, click **Add file** → **Upload files**
2. Drag the entire `empiricalatlas/` folder contents into the upload area
3. In the commit message box type: `Initial deploy`
4. Click **Commit changes**

> Note: GitHub's browser uploader handles folders. Drag the *contents* of the 
> empiricalatlas folder (index.html, hub.html, bc/, canada/, etc.) not the 
> folder itself.

### Option B — GitHub Desktop (recommended for ongoing updates)
1. Download GitHub Desktop: https://desktop.github.com
2. Clone your new repo to your computer
3. Copy all files into the cloned folder
4. Commit and push from the app

---

## Step 4 — Enable GitHub Pages
1. In your repo, click **Settings** (top tab)
2. Scroll to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Branch: **main**, Folder: **/ (root)**
5. Click **Save**
6. Wait ~60 seconds, then your site is live at:
   `https://YOUR-GITHUB-USERNAME.github.io/empiricalatlas`

---

## Step 5 — Connect your custom domain (empiricalatlas.com)

### In GitHub:
1. Go to Settings → Pages
2. Under **Custom domain**, enter: `empiricalatlas.com`
3. Click **Save**
4. Check **Enforce HTTPS** (after DNS propagates)

### In your domain registrar (where you bought empiricalatlas.com):
Add these DNS records:

**A records** (point apex domain to GitHub):
```
Type: A    Host: @    Value: 185.199.108.153
Type: A    Host: @    Value: 185.199.109.153
Type: A    Host: @    Value: 185.199.110.153
Type: A    Host: @    Value: 185.199.111.153
```

**CNAME record** (point www to GitHub):
```
Type: CNAME    Host: www    Value: YOUR-GITHUB-USERNAME.github.io
```

DNS changes take 15 minutes to 24 hours to propagate.
After propagation, `https://empiricalatlas.com` will serve your gate page.

---

## Step 6 — Test everything
1. Open `https://empiricalatlas.com` (or your github.io URL)
2. You should see the dark gate page
3. Enter any email + the access code: **EmpiricalAtlas2026**
4. You should land on the hub with BC and Canada cards
5. Click each atlas to confirm they load

---

## Updating content (adding new atlases or updating data)

### Browser method:
1. Go to your repo on GitHub
2. Navigate to the file you want to update (e.g. `canada/index.html`)
3. Click the pencil icon (Edit)
4. Paste the new content
5. Commit — live within ~30 seconds

### GitHub Desktop method:
1. Replace the file on your computer
2. Open GitHub Desktop → you'll see the change
3. Commit and Push → live within ~30 seconds

---

## Changing the access code in future

1. Generate a new SHA-256 hash of your new code at: https://emn178.github.io/online-tools/sha256.html
2. Open `index.html` in GitHub
3. Find this line:
   ```
   const VALID_HASH = 'a538788d4b15bd9711e9e7656f99f582047f99d2f3dae39ec7cead13c1eadf61';
   ```
4. Replace the hash value with your new hash
5. Commit — old code stops working immediately

---

## Adding a new province atlas (e.g. Alberta)

1. Build the Alberta atlas (using the shared build framework)
2. Save as `ab/index.html`
3. Upload to your repo under `ab/index.html`
4. Open `hub.html` and find the Alberta coming-soon card
5. Replace it with a live atlas card (copy the Canada or BC card pattern)
6. Update the "2 of 12 jurisdictions live" counter
7. Commit — Alberta goes live immediately

---

## Folder structure reference
```
empiricalatlas/           ← repo root
├── index.html            ← GATE (public entry point)
├── hub.html              ← HUB (auth-protected directory)
├── canada/
│   └── index.html        ← Canada Atlas
├── bc/
│   └── index.html        ← BC Atlas
├── ab/                   ← add ab/index.html when ready
├── on/
├── qc/
├── sk/
├── mb/
├── ns/
├── nb/
├── nl/
├── pe/
├── yt/
├── nt/
└── nu/
```

---

## Cost summary
- GitHub: Free
- GitHub Pages hosting: Free
- Domain (empiricalatlas.com): ~$15 CAD/year
- SSL certificate: Free (GitHub provides automatically)
- Total: ~$15/year

---

*Empirical Atlas — empiricalatlas.com*
