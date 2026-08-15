# Leor's List — Setup Guide

Your app is 4 small files: `index.html`, `manifest.json`, `icon-180.png`, `icon-192.png`, `icon-512.png`.
Put them all in the same place online, and you're done. Here's the whole process (~5 minutes).

---

## Part 1 — Put it online with GitHub Pages (free, permanent)

1. Go to **github.com** and sign up for a free account (skip if you have one).
2. Click the **+** in the top-right → **New repository**.
3. Name it `list` (or anything), leave it **Public**, check **"Add a README file"**, and click **Create repository**.
   - *Note: "Public" only means the app's code is public — your actual tasks never leave your phone.*
4. On the repository page, click **Add file → Upload files**, drag in all 5 files, and click **Commit changes**.
5. Go to **Settings** (tab at the top) → **Pages** (left sidebar).
6. Under "Branch", choose **main**, leave the folder as **/ (root)**, and click **Save**.
7. Wait ~1 minute, refresh the page, and you'll see your link:
   `https://YOURUSERNAME.github.io/list/`

Open that link on your iPhone — the app should load.

## Part 2 — Add it to your iPhone home screen

1. Open the link in **Safari** on your iPhone (must be Safari for this step).
2. Tap the **Share** button (square with the up arrow).
3. Scroll down and tap **"Add to Home Screen"**, then **Add**.

It now looks and opens like a real app — full screen, custom icon, no browser bars.

## Part 3 — Turn on push notifications (ntfy)

1. Install the free **ntfy** app from the App Store (by Philipp Heckel — it's open source).
2. In *your list app*, tap the **⚙︎** settings gear and copy your topic name (it looks like `leor-list-abc123`).
3. In the **ntfy** app, tap **+**, paste that exact topic name, and subscribe.
4. Allow notifications when ntfy asks.
5. Back in your list app's settings, tap **"Send a test push"** — your phone should buzz within a few seconds.

**Keep the topic name private** — anyone who knows it could send you notifications. You can change it anytime in settings (just re-subscribe in ntfy to the new name).

## How reminders actually work (the honest version)

- **Push notifications** arrive through ntfy even when your list app is closed. One limit: the free ntfy server can only schedule pushes up to **3 days ahead**. For reminders further out, the app quietly re-schedules the push the next time you open it within the 3-day window — so if you open the app every couple of days (you will — it's your to-do list), everything fires on time.
- **Email**: "Send it now" options open a pre-filled email in Gmail (or Apple Mail — switch in ⚙︎ settings) and you tap Send. **Scheduled** emails ("Schedule it" for work items, "Email at reminder time" for reminders) send themselves via ntfy's email bridge — no tap needed. Notes on those: they arrive *from* ntfy.sh, so mark the first one "not spam"; they follow the same 3-day scheduling window as push; and the free server only allows a handful of emails per day.
- **In-app**: overdue items turn red, due reminders show in an orange banner with snooze buttons (+1h / tomorrow), and the app icon shows a badge count of overdue items.
- **SMS** isn't possible from a web app without a paid service, so it's not included.

## Your data

Tasks, packing list, and archive are stored **on your phone** (in the browser's storage for your site). They never leave the device. Two things to know:

- Data is tied to that home-screen app — clearing Safari website data can erase it.
- If you ever get a new phone, the tasks won't transfer automatically (the app itself will, via your GitHub link).

## Making changes later

Ask Claude! Attach `index.html` (or point to your GitHub link), describe the change, then upload the new file to GitHub the same way as step 4 above ("Upload files" → overwrite → Commit). Your phone picks up the new version on next open — and your tasks are untouched, since they live on the phone, not in the file.
