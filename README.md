# My Trade Journal (Android)

A free, offline-first Android trading journal. No login, no subscription and no broker connection.

## Included
- Dashboard: net realised P&L, win rate, trade count, profit factor and average R multiple
- Trade records: symbol, market, long/short, entry, exit, quantity, charges, stop, target
- Trading process notes: setup, thesis, emotion, plan adherence, exit reason and lessons
- Edit/delete trades, search and filters
- Strategy P&L and discipline analytics
- Risk/reward calculator
- CSV export and JSON backup/restore
- Local device storage; no internet permission is requested

## Build an APK for free

### Option A — Android Studio
1. Install Android Studio on a computer.
2. Open this folder as an existing project.
3. Let Android Studio install the required Android SDK and sync Gradle.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

### Option B — GitHub Actions (cloud build)
1. Create a free GitHub account and a new repository.
2. Upload the contents of this folder to the repository's `main` branch.
3. Open the repository's **Actions** tab and run **Build My Trade Journal APK** (or push to `main`).
4. Open the completed workflow run and download the `My-Trade-Journal-APK` artifact.
5. Extract the artifact to get `app-debug.apk`.

## Important data note
Journal data is stored locally in the app's WebView storage. Export JSON backups regularly. Uninstalling the app or clearing its storage can erase data. CSV/JSON export opens Android's share sheet so you can save or send the backup.

## P&L assumptions
P&L is calculated as `(exit - entry) × quantity` for Long and reversed for Short, less the charges entered. For derivatives, enter the effective quantity including lot size. Enter all brokerage, taxes and other costs yourself. This is a journal, not a broker statement or tax ledger.
