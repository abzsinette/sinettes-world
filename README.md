# Sinette's world

An interactive portfolio: a sticker collage, a scroll-animated sudoku that turns into a map of Paris, and a desk you can explore — a mailbox, a playlist, a man'oushe map, and a scrapbook guestbook.

## Run it locally
Double-click `index.html` to open it in your browser.

## Files
- `index.html` — the whole site: structure, styles and animations.
- `stickers/` — all images (stickers, photos, desk scene).
- `firebase-config.js` — your Firebase keys for the guestbook.
- `firestore.rules` — the security rules for the guestbook database.

## Guestbook setup (Firebase)
1. Go to the Firebase console and create a project (Google Analytics is not needed).
2. **Build → Firestore Database → Create database.** Pick a location in Europe (e.g. `eur3`) and start in **production mode**.
3. In Firestore, open the **Rules** tab, paste the contents of `firestore.rules`, and click **Publish**.
4. **Project settings (gear icon) → General → Your apps → Web (`</>`).** Register an app (no hosting needed) and copy the `firebaseConfig` values.
5. Paste them into `firebase-config.js`, replacing the placeholders.
6. Upload the updated file to the repository.

Notes appear for everyone in real time. Visitors can add notes but can't edit or delete them. To remove a note, delete it in the Firebase console under **Firestore → guestbook**.

The Firebase web keys are safe to publish: access is controlled by the security rules, not by keeping the keys secret.

## Publish with GitHub Pages
1. Upload all files to a public repository.
2. **Settings → Pages →** Branch `main`, folder `/ (root)` → **Save**.
3. The site goes live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/` within a minute or two.
