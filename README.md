# 12-Week Transformation

A personal 12-week home workout, diet and habit plan as a single web app: workouts with animated exercise demos, an Indian vegetarian + egg diet plan, a desk-job movement routine, skin and lifestyle habits, and a tracker with charts.

It works offline and installs on an iPhone home screen like an app.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | App name, colours and icons for the home screen |
| `sw.js` | Offline support |
| `icons/` | App icons |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Put it on GitHub and your iPhone (about 10 minutes)

### 1. Create the repository
1. Sign in at github.com and tap **+ → New repository**.
2. Name it, for example `transformation`. Choose **Public** (GitHub Pages is free for public repositories).
3. Tap **Create repository**.

### 2. Upload the files
1. On the new repository page, tap **uploading an existing file**.
2. Drag in everything from this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, `.nojekyll` and the `icons` folder. (Or unzip `transformation-plan.zip` and drag its contents.)
3. Tap **Commit changes**.

> The `.nojekyll` file starts with a dot, so your computer may hide it. It's optional; everything still works without it.

### 3. Turn on GitHub Pages
1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**, branch **main**, folder **/ (root)**. Tap **Save**.
3. Wait 1–2 minutes. Your app is live at `https://YOUR-USERNAME.github.io/transformation/`.

### 4. Install on your iPhone
1. Open that link in **Safari** (it must be Safari).
2. Tap the **Share** button (square with an arrow), scroll down, tap **Add to Home Screen**, then **Add**.
3. Open it from the home screen: it runs full screen, without the browser bar, and works offline.

## Your data
- Ticks and check-ins are saved on the phone, inside the home-screen app.
- The home-screen app and Safari keep **separate** data, so always open it from the icon.
- Use **Tracker → Copy backup** every week or two and paste it into Notes. **Restore from backup** brings it back on any device.

## Updating the app
1. Upload the new `index.html` to the repository (it replaces the old one).
2. In `sw.js`, change `VERSION` (for example `transform-v2` to `transform-v3`) and upload it too.
3. Close and reopen the app on your phone twice to get the new version.

---
General fitness guidance, not medical advice. Check the plan with your doctor.
