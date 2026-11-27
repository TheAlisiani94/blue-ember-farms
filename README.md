# Blue Ember Farms

A web app for recording and analysing the farm's daily egg production, sales, customers, expenses, other income, egg stock and feed stock.

Staff sign in with their own email and password. Every change is saved to a shared Firebase database and shows up live on everyone's phone. If the network drops, entries are kept on the phone and sync when it comes back. The app can be installed on a phone's home screen like a normal app.

## What it does

- **Overview:** pick any time range and see crates collected and sold, egg sales, income, expenses, profit, lay rate, deaths and stock, each compared with the period before. Also shows the recent activity of every user.
- **Record:** daily count, sales (one buyer at a time), expenses (feed purchases add to feed stock), other income such as manure and old birds. Every entry is signed with the person's name and time.
- **Inventory:** egg stock and feed stock, with a ledger, physical counts, differences, days of feed left and a reorder date.
- **Charts, Growth, Customers, Money:** compare any figures by day, week, month or year; growth rates; top customers and who has stopped buying; monthly profit.
- **History:** see more about any entry, edit it, or (admins only) delete it.

## One-time setup (about 15 minutes)

### 1. Create the Firebase project (free)
1. Go to <https://console.firebase.google.com> and click **Add project**. Name it `blue-ember-farms`. Google Analytics is not needed.
2. **Build → Firestore Database → Create database.** Choose a location close to Nigeria (for example `europe-west`), start in **production mode**.
3. **Build → Authentication → Get started → Email/Password → Enable.**
4. **Project settings (gear icon) → Your apps → Web (`</>`)**. Register an app called `Blue Ember Farms`. Copy the `firebaseConfig` values into `firebase-config.js` in this repository and commit.

### 2. Lock down the database
1. Open `firestore.rules` in this repository and replace `owner@example.com` with the owner's login email (add more admin emails separated by commas).
2. In Firebase: **Firestore Database → Rules**, paste the whole file and click **Publish**.

Everyone who is signed in can read, add and edit records. Only the emails in that list can delete records. Nobody can change the activity log.

### 3. Add staff accounts
**Authentication → Users → Add user** for each person (email + temporary password). They can use **Forgot password?** on the sign-in screen to set their own.

### 4. Turn on the website
1. In this GitHub repository: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root → Save.**
2. After a minute the site is at `https://thealisiani94.github.io/<repo-name>/`.
3. In Firebase: **Authentication → Settings → Authorized domains → Add domain → `thealisiani94.github.io`**.

### 5. Load the notebook records
Sign in as the owner. On an empty database the Overview shows **Import the notebook records (May–Nov 2026)**. Tap it once. It loads the 184 days typed up from the notebook (`data/notebook-2026.json`).

## Install on a phone
Open the site in Chrome (Android) or Safari (iPhone) → menu → **Add to Home screen**.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole app |
| `firebase-config.js` | Your Firebase project settings (fill in once) |
| `firestore.rules` | Who can read, write and delete |
| `data/notebook-2026.json` | Notebook records, May–November 2026 |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | Home-screen install and offline start-up |

## Data stored
`days` (one per date), `sales`, `expenses`, `income`, `feed` (feed counts), `log` (activity), `settings/feed`. Each entry stores who saved it (`by`, `savedBy`) and when (`savedAt`).
