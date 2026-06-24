# 👑 Gambler Queen — Profile Page

A dark royal casino-themed profile page. Built with plain HTML + CSS — no frameworks, no build step needed.

---

## 📁 Project Structure

```
gambler-queen/
├── index.html        ← Main page
├── style.css         ← All styles
├── images/
│   └── profile.jpg   ← Profile photo (swap this to change photo)
└── README.md
```

---

## 🖼️ How to Change the Profile Photo

1. Drop your new photo into the `images/` folder  
   e.g. `images/myphoto.jpg`

2. Open `index.html` in VS Code and find this line (around line 25):
   ```html
   <img src="images/profile.jpg" alt="Gambler Queen" />
   ```

3. Change `profile.jpg` to your new filename:
   ```html
   <img src="images/myphoto.jpg" alt="Gambler Queen" />
   ```

4. Save → preview in browser → done!

> 💡 **Tip:** Best photo size is square (e.g. 400×400px). The CSS uses `object-fit: cover` so it crops nicely no matter what size you upload.

---

## 🚀 Deploy to Vercel (Free)

### Step 1 — Push to GitHub

```bash
# In your terminal, inside this folder:
git init
git add .
git commit -m "initial commit"

# Create a new repo on github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/gambler-queen.git
git branch -M main
git push -u origin main
```

### Step 2 — Deploy on Vercel

1. Go to **[vercel.com](https://vercel.com)** and sign in (or sign up free)
2. Click **"Add New Project"**
3. Click **"Import"** next to your `gambler-queen` repo
4. Leave all settings as default — Vercel auto-detects plain HTML
5. Click **"Deploy"**

✅ Your site is live in ~30 seconds at a URL like:  
`https://gambler-queen.vercel.app`

### Step 3 — Update & Redeploy

Every time you push to GitHub, Vercel **auto-redeploys**:

```bash
# After making changes (e.g. new photo):
git add .
git commit -m "update profile photo"
git push
```

Vercel picks it up automatically — no manual steps.

---

## ✏️ Other Quick Customizations

| What to change | Where |
|---|---|
| Telegram link | `index.html` — the `<a href="...">` on the CTA button |
| Member count | `index.html` — search `100k+` |
| Stats (120+, etc.) | `index.html` — inside `.stats-grid` |
| Name text | `index.html` — `<h1 class="queen-name">` |
| Colors / fonts | `style.css` — `:root` variables at the top |

---

## 🌐 Live Preview (local)

Just open `index.html` in any browser — no server needed.

Or use VS Code Live Server extension for hot reload.
