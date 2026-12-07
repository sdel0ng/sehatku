# SehatKu 🌿

**SehatKu** is a lightweight calorie & health tracker that runs entirely in the browser — a single HTML file, nothing to install. It works fully offline without an account; a free, optional account adds cloud sync between devices, friends and chat. The interface is in Bahasa Indonesia.

Current version: **2.9** (see the [Changelog](#changelog)).

**▶️ Try it online: https://sdel0ng.github.io/sehatku/** — works on phones too. Without an account your data stays in your own browser; it is only uploaded if you sign in.

**📱 Android app: [download SehatKu.apk](https://github.com/sdel0ng/sehatku/releases/latest/download/SehatKu.apk)** (Android 7.0+, about 0.2 MB).

**💻 PC / laptop & 🍎 iPhone / iPad:** open the [online version](https://sdel0ng.github.io/sehatku/#pasang) and tap **📲 Pasang aplikasi**. See [Install on PC, iPhone & iPad](#-install-on-pc-iphone--ipad).

## Features

The menu has five entries: 🏠 **Beranda** · 📝 **Catat** (Makanan · Olahraga · Berat, picked with the small buttons at the top of the page) · 📊 **Statistik** · 💬 **Teman** · 👤 **Profil**. Catat returns to the page you used last; links such as `#berat` still open the page directly.

- **🏠 Beranda (dashboard)** — remaining calories with protein/carbs/fat (and what that is in food, e.g. "≈ 2 🍌 pisang goreng"), four quick buttons (🍽️ log food, 💧 +1 glass of water, 🏃 exercise, ⚖️ weight), today's meals, water, weight & BMI, steps & sleep, and tips for the day.
- **📝 Catat → Makanan (food log)** — 1,131 foods and drinks with typical portions and food emoji, in 22 categories: staples, animal & plant proteins, vegetables, local fruit, drinks & *jamu*, 🧃 **packaged drinks** (Teh Botol, Teh Pucuk, Ultra Milk, Pocari, Good Day, Coca-Cola …), snacks, 🍿 **supermarket snacks** (Chitato, Qtela, Beng-Beng, SilverQueen, Roma, Tango, Pocky …), *kue & jajan pasar*, ready meals, regional dishes from Aceh to Papua, street food (*kaki lima*), cafés & coffee, restaurants, Japanese/Korean/Asian, Chinese food, food courts & fast food, desserts, packaged & instant products (Indomie, Mie Sedaap, nuggets, bread, ice cream …), healthy & diet and condiments. Branded products use the values from their nutrition label (*Informasi Nilai Gizi*) per serving or per pack, as stated in the portion; everything else is an estimate for a typical portion. Search understands common spellings (*coklat* = *cokelat*, *telor* = *telur*, *mi* = *mie*, *sop* = *sup*, *nasgor*) and brand spellings (*lays*, *bengbeng*, *indomi*, *walls*, *nescafe*); long lists load 150 at a time (**Tampilkan … lagi**). Manual entries saved to "Makanan saya", "same as yesterday", editable portions and undo on delete.
- **📝 Catat → Olahraga (exercise)** — 20 activities; calories from MET × body weight × duration; weekly active minutes vs. the WHO 150-minute guideline.
- **📝 Catat → Berat (weight)** — weight & waist log, trend chart, kg/week trend, estimated goal date, BMI per Kemenkes RI, WHO Asia-Pacific or WHO.
- **📊 Statistik** — 7/14/30-day averages, days on target, estimated deficit, a daily calorie chart, macro split and top calorie sources. The 📅 **Konsistensi mencatat** card shows your current and longest logging streak, total days logged and a 12-week calendar.
- **💬 Teman (friends)** — with a free account: 🌏 **Ruang publik** (everyone on SehatKu, add friends with one tap) and chat (see [below](#-accounts-friends--chat)).
- **👤 Profil** — personal data and targets, 🎨 **Tema warna** (six colour themes, free to pick), ☁️ account & sync, JSON backup/restore, CSV export for Excel and 📲 **Pasang aplikasi**, with install buttons for Android, iPhone/iPad and PC.

### No more games or pets (v2.7)

Up to version 2.6 SehatKu also had a game layer: the mascot Bro Koli, XP & levels, daily missions, badges, the weekly boss, Tangkap Sayur, Tebak Kalori, Peta Nusantara, treasure chests & the sticker album, the Starter Pack, and pets with their own houses and visits. Version 2.7 removes all of it, so SehatKu is simply a calorie and health tracker.

Nothing in your data was deleted. Old XP, badges and pets stay in your records and backups and keep syncing with your account; the app just doesn't show them. The colour themes that used to be level rewards are now free for everyone.

## How to use

1. Open the [online version](https://sdel0ng.github.io/sehatku/), **or** download `SehatKu.html` (and `SehatKu.ico` if you want a desktop shortcut icon) and open it in Microsoft Edge or Google Chrome.
2. Fill in your profile on first launch (the starting numbers are only examples). After you save it, a 📖 **Panduan singkat** (quick guide) explains the app in a few short steps. Reopen it any time from the Profil tab.
3. Optional: install it as an app with **Profil → 📲 Pasang aplikasi**. On Android that is the APK; on iPhone/iPad and PC see [below](#-install-on-pc-iphone--ipad).
4. Optional: create a free account (💬 Teman tab or Profil) to sync between devices and add friends — see [Accounts, friends & chat](#-accounts-friends--chat).

**Windows desktop shortcut (optional):** create a shortcut with target

```
"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --app="file:///C:/path/to/SehatKu.html"
```

and set its icon to `SehatKu.ico` — the app then opens in its own window.

## 📱 Android app

Download **[SehatKu.apk](https://github.com/sdel0ng/sehatku/releases/latest/download/SehatKu.apk)** on your phone, open it and allow *“install from this source”* when Android asks. SehatKu is not on the Play Store; the APK is signed by the SehatKu maintainer (certificate SHA-256 `0F:3C:E8:14:C2:E1:A7:28:1C:03:60:0E:37:5F:8D:6B:EA:93:BA:6C:D1:AA:93:1B:83:62:22:CD:41:37:C4:A7`).

- **Works offline** from the first launch, because the whole app is inside the APK.
- **Updates inside the app:** when a new version is published, **Perbarui** downloads it within the app, with no reinstall. If a new APK is ever needed, the app says so.
- **Backups:** Profil → Export backup opens Android's save dialog, and Import backup opens the file picker.
- **Your data:** without an account the app keeps its own records on that phone (move them with Export/Import backup). Sign in with the same account in the app and on the website to keep both in sync.
- **Sign-in:** email & password — the same account as on the website.

## 💻 Install on PC, iPhone & iPad

SehatKu installs straight from the [online version](https://sdel0ng.github.io/sehatku/) as an app (a *progressive web app*). It is free and needs no app store. The installed app gets its own icon and window, opens without internet and updates itself like the website. Every copy has the 📲 **Pasang aplikasi** card in Profil with three buttons — 🤖 Android, 🍎 iPhone / iPad, 💻 PC / Laptop. The button for the device you are on is highlighted. On another device, the button shows a QR code and the link to open there.

- **💻 PC / laptop (Windows, Mac, Linux, Chromebook):** in Microsoft Edge or Google Chrome, click **💻 PC / Laptop** → **Instal**. SehatKu then appears in the Start menu or Launchpad and can be pinned to the taskbar. You can also use the install icon at the right of the address bar, or Edge's menu **⋯ → Aplikasi → Instal SehatKu**. On a Mac with Safari, use **File → Tambahkan ke Dock**. Firefox can't install web apps. In Edge and Chrome the installed app shares its records with the website in that browser.
- **🍎 iPhone / iPad:** open the online version in **Safari**, tap **Bagikan** (the square with an arrow), then **Tambah ke Layar Utama** → **Tambah**. On iOS 16.4 or later this also works from Chrome or Edge. iOS keeps a home-screen app's storage separate from Safari, so sign in to your account (or use Export/Import backup) to bring your records along. SehatKu is not in the App Store.
- **On the Beranda tab** the online version shows a small *Pasang SehatKu* banner on phones, and on PCs whose browser can install apps. Tap × to hide it on that device.
- **Downloaded `SehatKu.html` files** can't be installed (browsers only install from a website). The 💻 button there opens the online version instead. A downloaded file still works offline in any browser as before.

## 🌐 Accounts, friends & chat

The online features are live since v2.0; since v2.1 they have their own 💬 **Teman** tab. They are optional: without an account everything else keeps working offline.

**Getting started:** open the 💬 **Teman** tab (or **Profil → Akun & sinkronisasi**), tap **✉️ Masuk / daftar dengan email**, choose **Daftar baru**, enter your email and a password (at least 6 characters), then pick a username. Sign in with the same email and password on your other devices. Forgot the password? **Lupa password?** sends a reset email.

- **Account & sync:** your records (food, exercise, weight, water, settings …) sync to your account automatically after every change and whenever the app opens. The first time you sign in on a device that already has records while your account has records too, SehatKu asks what to do: 🔀 **Gabungkan** (merge both, recommended), ☁️ **Pakai data akun** or 📱 **Pakai data perangkat ini**. Closing that dialog cancels the sign-in and leaves the device untouched.
- **Signing out & deleting:** when signing out you can keep a copy on the device or wipe it (for shared devices). **Hapus akun & catatan di cloud** in Profil deletes the account together with its cloud records, username, friendships and chats; the records on the device stay.
- **🌏 Ruang publik:** a list of everyone on SehatKu who chose to be listed, most recently active first (20 at a time, **Muat lagi** for more). Each person shows a letter avatar, their logging streak and whether they are online; tap **➕ Tambah** to send a friend request straight away. You appear there by default; switch it off under **✏️ Ubah** on the Teman tab — friends can still find you by username.
- **Username & search:** pick a unique username (3–20 characters: a–z, 0–9, `.` or `_`); the search box in Ruang publik finds people by part of their username.
- **Friends:** send, accept, decline or cancel requests; remove friends; block users (a blocked user can't send you requests).
- **Chat:** the **💬 Chat** list on the Teman tab shows friend requests and your friends with the latest message. Chats open full screen on phones and next to the list on wide screens; the phone/browser **Back** button closes a chat. Emoji stickers, unread markers, read receipts and live delivery while the app is open. Pet visits from older versions stay in the history as plain messages.
- **💬 Mini chat (PC / laptop):** on wide screens a **Chat** column sits to the right of every page. It lists your friends, with new messages on top, a red dot for unread and a green dot for who is online. Click a friend and a small chat window opens in the corner. You can keep chatting while you log food or check stats, and switching tabs doesn't close it. **⤢** opens the full chat on the Teman tab, **×** closes the window and **»** shrinks the column into a round 💬 button at the bottom right (**«** brings it back). The button is also used on narrower laptop screens (1024–1199 px). Phones and tablets keep using the Teman tab.
- **💬 Chat popup:** a new message pops up as a card at the top of the screen (top right on PCs, beside the chat column) with the sender, the message, a **Balas cepat…** box to answer right there and **Buka chat** (the mini chat on PCs, the Teman tab elsewhere). It disappears after a few seconds unless you are typing in it; messages that arrive while SehatKu is minimized pop up when you come back. The Teman tab shows a count and the window title starts with the number of unread chats, e.g. *(2) SehatKu*.
- **🔔 Windows / phone notifications:** turn them on with **Aktifkan** on the Teman tab, **Profil → 🔔 Notifikasi chat** or the 🔔 in the chat column, and allow notifications when the browser asks. New messages and friend requests then also appear as Windows notifications (Mac, or the phone's notification bar in Chrome on Android) while SehatKu is minimized, in a background tab or behind other windows; clicking one opens the chat. The popup and the notifications can be switched on and off separately on each device.
- **Privacy:** other signed-in users can only see your username, display name, logging streak (how many days in a row you have logged) and when you were last active. Food logs, weight and other health data stay private to your account. Everything is protected by [`firestore.rules`](firestore.rules).
- **Limits:** notifications only arrive while SehatKu is open somewhere (minimized is fine). When it is fully closed, nothing is sent — that needs a small push server, which the free Firebase plan doesn't include. The Android app (APK) shows the in-app popup but no system notifications yet. Sign-in is by email only for now; Google sign-in may be added later.

### Firebase backend (maintainers)

The online features use the Firebase project **`sehatku-sdel0ng`** on the free Spark plan: Authentication (Email/Password) and Cloud Firestore (region `asia-southeast2`, Jakarta). The web config in `const CLOUD_CONFIG` in `SehatKu.html` is public by design; access is controlled by [`firestore.rules`](firestore.rules).

- **Rules & indexes:** after editing [`firestore.rules`](firestore.rules) or [`firestore.indexes.json`](firestore.indexes.json), deploy both with the Firebase CLI: `firebase deploy --only firestore` (from a folder whose `firebase.json` points at the two files). Ruang publik needs the composite index on `profiles` (`listed` ↑, `lastSeen` ↓); deploy rules and indexes **before** publishing an app version that relies on them.
- **Google sign-in (optional):** enable the Google provider under Authentication → Sign-in method, set `const CLOUD_GOOGLE = true;` in `SehatKu.html` and publish a new version. Google sign-in only works on the website (authorized domain `sdel0ng.github.io`); the Android app and downloaded copies keep using email.
- **Older app versions:** the rules still accept the 2.6 profile fields (level, badges, pet, house) and pet-visit documents, so copies that haven't updated keep working. Version 2.7 publishes fixed placeholder values (level 1, 0 badges, an empty pet, no house) and no longer uses visits, so no rules change was needed.
- **Own backend / offline build:** for a fork, create a Firebase project, enable Email/Password, create a Cloud Firestore database in production mode, publish `firestore.rules`, register a Web app and paste its config into `CLOUD_CONFIG`. With `const CLOUD_CONFIG = null;` the app is fully offline and the account features are hidden.

## Updates

- **Online version:** SehatKu checks for a new version when it opens (and every few hours while it stays open). When one is published, a banner appears: tap **🔄 Perbarui** to load it. You can also check manually in **Profil → Versi aplikasi**. Updates never touch your data.
- **Downloaded file:** the app still tells you when a new version is out. Choose **Unduh file terbaru** and replace your old `SehatKu.html` (your data lives in the browser, not in the file), or switch to the online version.
- **Installed app (PC, iPhone/iPad):** works like the online version — **🔄 Perbarui** loads the new version. A small service worker (`sw.js`) always asks the website first and only uses its saved copy of the app when you are offline, so updates are never held back.

### Publishing a new version (maintainers)

1. Bump `APP_VERSION` in `SehatKu.html`.
2. Put the same version, the date and 1–3 short notes (in Indonesian, shown to users) in `version.json`.
3. Commit both files together to `main`. GitHub Pages publishes them within about a minute, and every open copy of the app (including the Android app) picks up the new version on its next check.
4. Only when the Android shell itself changes: bump `versionCode` in `android/app.json`, run `python android/build_apk.py`, upload `android/build/SehatKu.apk` to a new GitHub Release and set `"apk"` in `version.json` to the new `versionCode`. The build needs JDK 17, Android build-tools 34, platform 34 and the **private signing key**. The key is never in this repository, and every APK must use the same key or phones refuse the update.
5. The installable web app uses `manifest.webmanifest`, `sw.js` and the icons `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` and `apple-touch-icon.png` next to `SehatKu.html`. They don't need changes for a normal release; `sw.js` is network-first, so a new `SehatKu.html` reaches installed apps on its own.

## Data & privacy

Without an account, all data — logs, settings and any XP or pets from versions before 2.7 — is stored only in the browser's `localStorage` and nothing is sent anywhere. It belongs to that browser profile only, and clearing browser data deletes it, so use **Export backup** (Profil tab) regularly or sign in. Backups contain everything, including the hidden game progress from earlier versions. Older v1.0 backups can still be restored.

With an account, your records are also stored in Cloud Firestore (Google Firebase, Jakarta region) under your account, where only you can read or change them. Your email is used for sign-in and password resets only. Your public profile (username, display name, logging streak and last-active time) is visible to other signed-in users so friends can find you, and is listed in Ruang publik unless you switch that off. It also holds fixed placeholders for the old level, badge and pet fields, which the database rules still require; your real XP and pets are not published. Friend requests and chats are visible only to the two people involved.

Without an account, the online version and a downloaded copy keep **separate** data (each browser/site has its own storage). To move your history, sign in to the same account in both, or use **Export backup** in one and **Import backup** in the other.

To look for updates, the app downloads the small public `version.json` from GitHub Pages; nothing about you or your data is sent.

The online version and installed apps keep a copy of the app files (not your data) in the browser's cache, so they can open offline.

## How targets are calculated

- BMR (Mifflin-St Jeor): 10 × weight (kg) + 6.25 × height (cm) − 5 × age + 5 (men) or − 161 (women)
- TDEE = BMR × activity factor (1.2–1.9)
- Daily target = TDEE − chosen deficit (250–1,000 kcal), never below 1,500 kcal (men) / 1,200 kcal (women)
- Protein 1.6 g/kg (goal weight when losing), fat ≈ 27 % of energy, carbohydrate = remainder
- Water ≈ 30 ml/kg body weight

## Changelog

- **2.9** — 💬 **Chat popup & 🔔 Windows notifications.** New messages now pop up as a card at the top of the screen with a quick-reply box, so you can answer without leaving the page you're on. Turn on **Notifikasi Windows** and messages and friend requests also show up as Windows notifications (or phone notifications in Chrome) while SehatKu is minimized or behind other windows; clicking one opens the chat. Settings are under the Teman tab, **Profil → 🔔 Notifikasi chat** and the 🔔 in the chat column.
- **2.8** — 🛒 **Supermarket snacks & packaged drinks: 193 more items (1,131 in total).** Two new categories: 🍿 **Snack supermarket** (70 chips, biscuits, wafers, chocolate bars, candy & nuts — Chitato, Lay's, Qtela, Taro, Chiki, Roma, Biskuat, Good Time, Tango, Beng-Beng, SilverQueen, KitKat, Pocky, Yupi …) and 🧃 **Minuman kemasan** (46 bottled, boxed and sachet drinks — Teh Botol, Teh Pucuk, Fruit Tea, Ultra Milk, Pocari Sweat, Good Day, Kopiko 78°C, Coca-Cola, Buavita, NutriSari, Luwak White Koffie …). Packaged & instant gets Indomie and Mie Sedaap flavours, Pop Mie, Samyang, nuggets, Sari Roti and Wall's/Aice/Campina ice cream. Branded values follow the products' nutrition labels. Also new: home-style dishes (ketupat opor, tahu gimbal, sambal goreng kentang ati …), warung drinks (es soda gembira, teh telur, jamu temulawak …), juices and fruit. Search understands brand spellings like *lays*, *bengbeng* or *indomi*. Existing foods keep their values.
- **2.7** — 🎯 **SehatKu is now a plain calorie tracker.** Games and pets are gone: Bro Koli, XP & levels, daily missions, badges, the weekly boss, Tangkap Sayur, Tebak Kalori, Peta Nusantara, treasure chests & stickers, the Starter Pack, pets, pet houses and pet visits. The menu is now 🏠 Beranda · 📝 Catat · 📊 Statistik · 💬 Teman · 👤 Profil. Beranda shows calories, macros, meals, water, weight & BMI, steps & sleep and tips, with nothing folded away. Statistik gets a 📅 **Konsistensi mencatat** card (logging streak, record, total days and a 12-week calendar). All six colour themes are free in **Profil → 🎨 Tema warna**. Friends see a letter avatar and your logging streak instead of a pet; your level, badges and pets are no longer shown to others. Nothing in your data was deleted: old XP, badges and pets stay in your records, backups and account sync. Old links (`#prestasi`, `#seru`, `#pet`) open Statistik or Beranda.
- **2.6** — 🍱 **606 more foods and drinks (938 in total).** Five new categories: 🍛 **Masakan daerah** (84 regional dishes from Aceh to Papua — mie Aceh, gudeg, rawon, coto Makassar, ayam betutu, papeda …), 🍡 **Kue & jajan pasar**, 🥢 **Jepang, Korea & Asia**, 🛒 **Kemasan & instan** and 🥗 **Sehat & diet**. Plus more home-style proteins, vegetables, local fruit, drinks & *jamu*, snacks, café, restaurant, dessert and fast-food items. Search now understands common spelling variants, and long lists load 150 at a time so the page stays fast. Existing foods keep their values; a few moved into the new categories (e.g. klepon → Kue & jajan pasar, sushi & bibimbap → Jepang, Korea & Asia).
- **2.5** — ✨ **Simpler layout.** The menu went from ten entries to six: 🏠 Beranda, 📝 Catat (Makanan · Olahraga · Berat), 📈 Progres (Statistik · Prestasi), 🎮 Seru (Game · Pet), 💬 Teman and 👤 Profil, with small sub-menu buttons at the top of grouped pages. On phones the bottom bar now has readable labels instead of ten squeezed icons. Beranda is about half as long: calories, quick buttons, meals, water and Bro Koli stay on top, and the rest moved into **➕ Lihat lebih lengkap**. Nothing was removed; a one-time message explains where everything went.
- **2.4** — 💬 **Mini chat** for PCs and laptops: a Chat column beside every page shows your friends, unread messages and who is online. Clicking a friend opens a small chat window that stays open while you move between tabs. It can be shrunk to a round 💬 button, and **Balas** on a new-message pop-up now opens it right where you are.
- **2.3** — 📲 **Install SehatKu anywhere:** a new **Pasang aplikasi** card in Profil has buttons for 🤖 Android (APK), 🍎 iPhone / iPad (Add to Home Screen, with step-by-step help) and 💻 PC / laptop (one-click install in Edge/Chrome on Windows, Mac, Linux and Chromebook). Installed apps get their own icon and window and open offline. On another device, each button shows a QR code to scan. The online version shows a small dismissible install banner on Beranda, and the quick guide gets an install step. The Android-only card is replaced.
- **2.2** — 🍜 **220 new foods and drinks** (332 in total) in six new categories: street food (*kaki lima*), cafés & coffee, restaurants, desserts, food courts & fast food and Chinese food; the category chips scroll sideways on phones. A few existing items moved into the new categories (e.g. kopi susu gula aren → Kafe & kopi, martabak manis → Jajanan kaki lima). 🎒 **Starter Pack** for new players: 11 first-step missions with extra XP plus a 300 XP bonus, about Level 5 on day one. 📖 **Panduan singkat**: a six-step quick guide that opens after the first profile save and from Profil any time. Existing records are unchanged.
- **2.1** — 💬 New **Teman** tab: friends, requests and chats on one page (no longer in the Pet tab); chats open full screen on phones and side by side on wide screens, and the Back button closes them. 🌏 **Ruang publik** lists everyone on SehatKu, newest activity first, with one-tap **➕ Tambah** and a peek at their house; you can hide yourself from it. New messages pop up with a **Balas** button, and the unread count shows on the Teman tab and in the window title. Fixed: friends' houses now show their real furniture and all their pets.
- **2.0** — 🌐 **SehatKu is online.** Free accounts with email & password: records sync between phone, laptop and the Android app (merge on first sign-in, nothing gets lost). Usernames, friend search and requests, 💬 chat with stickers, 🐾 pet visits with notes and gifts, and 🏠 friends' houses with their furniture and pets. Health data stays private; friends only see your public pet profile. Without an account everything keeps working offline as before.
- **1.9** — 🏠 Bigger two-room pet house (swipe on phones, full width on laptops). 🚶 Pets walk around by themselves with emotes. 🐾 Adopt up to 8 pets — slots unlock with level — and pick one ⭐ assistant. The floating pet also takes short strolls. Friends will see all your pets walking in your house once accounts are on.
- **1.8** — 🛋️ Furniture rewards: 36 furniture pieces, 5 wallpapers and 4 floors unlock as you level up (something new on every level up to 30). New decorate mode: add, drag, flip, resize, store and reset; the pet's house keeps its proportions on every screen and is shared with friends when accounts are on.
- **1.7** — 🫧 The pet now floats over the app and follows you between tabs: perches on the active tab, looks at your finger/mouse, announces what you log, cheers on level-ups and brings friend news. Tap for tips, drag to move it, or turn floating off in the Pet tab.
- **1.6** — 🐾 **Pet asisten**: adopt a pet that grows with your level (15 pets, 4 growth stages), lives on the dashboard as an assistant with actionable tips, and has its own home. Prepared (switched on when accounts launch): usernames, friend search, friend requests, chat, sending your pet to visit friends with a note and gift, blocking. New 🐾 Pet tab.
- **1.5** — Android app (APK) published on GitHub Releases: works offline, saves backups through Android's save dialog and updates itself inside the app. The website's Profil tab shows an “📱 Aplikasi Android” download card.
- **1.4** — Level rewards: a treasure chest every level-up, the 36-sticker Album Stiker Nusantara (with duplicate stars), outfits for Bro Koli, six colour themes and big rewards at Level 10, 20, 30 and every 10 levels after. New arcade game **Tangkap Sayur**. Players already above Level 1 get their earlier chests straight away.
- **1.3** — Update checker: a banner tells you when a new version is published, **Perbarui** loads it in one tap on the online version, and downloaded copies can fetch the newest file. Manual check in Profil → Versi aplikasi; a short "diperbarui ke versi …" message confirms each update.
- **1.2.1** — Public release on GitHub Pages. New users start with neutral example values (165 cm, 65 kg) instead of personal ones; existing saved data is unchanged.
- **1.2** — New **Seru** tab: weekly boss battle, Tebak Kalori quiz, Peta Nusantara journey map, joke corner and Statistik Kocak. Tap Bro Koli for a joke, boss HP on the dashboard, food emoji in the food log and 5 new badges (30 total). Existing data is kept; bosses already beaten in earlier weeks and your current city are filled in quietly from your logs, and a one-time popup introduces the new tab.
- **1.1.1** — Added Nasi katsu ayam, Chicken katsu and Milo (sachet, UHT box, es Milo). Milo values follow the official Indonesian MILO labels; katsu and es Milo are estimates. Katsu now counts as fried food and Milo as a sweet drink for missions and badges.
- **1.1** — Gamification: mascot Bro Koli, XP & levels, streaks, daily missions, 25 badges, celebrations, the Prestasi tab and fun facts. Existing data is kept. On the first launch after updating, badges already earned from earlier logs unlock quietly, without a flood of popups, and a one-time intro explains the new features.
- **1.0** — First release.

## Disclaimer

Food nutrition values and exercise calories are estimates. SehatKu is a self-monitoring aid, not medical advice — consult a doctor or dietitian if you have a medical condition.
