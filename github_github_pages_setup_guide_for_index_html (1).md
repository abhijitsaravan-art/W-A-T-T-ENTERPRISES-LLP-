# Publish `index.html` to GitHub & Get a Live QR Link

I cannot connect directly to your GitHub account or push repositories on your behalf, so follow these steps to host `index.html` on **GitHub Pages** and get a public URL that works when customers scan your QR codes on their phones.

---

## Step 1: Save Your File as `index.html`
1. Copy the full contents of **`index.html`** from the code editor on the right.
2. Create a new folder on your computer (for example, `saligao-qr-hub`).
3. Paste the code into a file named **`index.html`** (make sure the filename is lowercase `index.html`, not `index.html.txt`).

---

## Step 2: Create a GitHub Repository
1. Sign in to [GitHub](https://github.com) and click **New** (`+` icon in the top-right corner) to create a repository.
2. Name it something clear, such as `saligao-qr-hub`.
3. Set visibility to **Public** (required for free GitHub Pages hosting).
4. Click **Create repository**.

---

## Step 3: Upload `index.html` (Choose Option A or Option B)

### Option A: Upload Directly in Browser (Easiest)
1. On your new repository page, click **uploading an existing file** (or **Add file → Upload files**).
2. Drag and drop your **`index.html`** file into the upload box.
3. Click **Commit changes**.

### Option B: Push Using Git Commands in Terminal
Run these commands inside your `saligao-qr-hub` folder (replace `YOUR-USERNAME` and `saligao-qr-hub` with your actual GitHub username and repo name):

```bash
git init
git add index.html
git commit -m "Add Wilbur Ticlo Common QR Scanner & Loyalty Hub"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/saligao-qr-hub.git
git push -u origin main
```

---

## Step 4: Enable GitHub Pages to Get Your Live Link
1. In your GitHub repository, open **Settings** (top tab).
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment → Branch**, select **`main`** and keep the folder as **`/ (root)`**, then click **Save**.
4. Wait 1–2 minutes for GitHub to build the site. Your live link will appear at:
   `https://YOUR-USERNAME.github.io/saligao-qr-hub/`

---

## Step 5: Regenerate & Print Your QR Codes Using the Live Link
1. Open your live GitHub Pages URL (`https://YOUR-USERNAME.github.io/saligao-qr-hub/`).
2. Go to **2. QR Codes & Scanner** (or use the Common QR card at the top).
3. Download or print your QR standees—because they are generated from the live page URL, scanning them with any phone camera will open your portal directly.