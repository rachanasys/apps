# Opportunity Tracker

Log your opportunities, record the effort you put in, plan what more you need to do, and see your follow-through in analytics.

## What it does

- **Accounts:** sign up, log in, log out. Each person sees only their own data.
- **Log an opportunity:** title, category, priority, status, who gave it, dates, why it matters, and *what I owe it*.
- **What more I need to do:** a checklist of next steps that drives the progress bar.
- **Efforts I've made:** dated entries with minutes, what you did, and a note.
- **Progress notes:** reflections on how it is going.
- **Dashboard analytics:** effort per week, status mix, 12-week consistency heatmap, hours by opportunity and category, day streak, follow-through rate, and a "needs attention" list.
- **Backup:** export and import all data as JSON.

## Two modes

### 1. Demo mode (default, zero setup)
Works the moment you upload it. Accounts and data are stored **only in each visitor's own browser** (localStorage). Passwords are salted and hashed (PBKDF2), but this is not a real server login:

- no login from another device or browser
- data disappears if the visitor clears site data
- anyone with access to that browser profile can read the stored data

Fine for a free tool people use on one device. Tell users to use **Export my data** for backups.

### 2. Cloud mode (real accounts, syncs across devices)
Uses Firebase Authentication and Firestore. Free tier is plenty for a small audience.

1. Go to https://console.firebase.google.com and create a project.
2. **Build → Authentication → Get started.** Enable **Email/Password** (and **Google** if you want that button).
3. **Authentication → Settings → Authorised domains:** add `rachanasys.github.io`.
4. **Build → Firestore Database → Create database** (production mode).
5. In Firestore **Rules**, paste this and publish (it lets each user read and write only their own document):

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{userId} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
     }
   }
   ```
6. **Project settings → General → Your apps → Web app (`</>`)**. Register an app and copy the config object.
7. Open `firebase-config.js` and replace `null` with that config. Commit and push.

The config keys are safe to be public. The Firestore rules above are what protect the data.

If the config is missing or Firebase fails to load, the app falls back to demo mode automatically.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page structure |
| `app.css` | Styles (light and dark) |
| `app.js` | All app logic |
| `firebase-config.js` | Optional cloud settings |

Put this folder at `app/` next to the book's `index.html` so the book's "Tracker" links work.
