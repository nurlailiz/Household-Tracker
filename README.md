# Our Home — Household Tracker

A shared web app for two people, built on **Firebase**. You each sign in with a **username and password**, and everything syncs live between your phones. It keeps working offline and catches up when you're back online. **Only your two accounts can get in.**

## Modules

**Getting around:** tap the pill at the bottom centre (it shows the section you're in, e.g. *☰ Health*). The sections fan out above it as bubbles (❤️ Health · 🐱 Cats · 💸 Spending · 📒 Budget · 🛒 Grocery, each always in the same spot); tap one to go there. Tap ✕ or the dimmed background to close. A red dot on the pill means something in Grocery is expiring soon.

### ❤️ Health (private)
The first screen: your own health tracker. **Only you can see your readings.** Your husband has his own, and neither of you can open the other's (the database rules enforce this, like Budget). Health readings never show up in Recent activity.
- **Tiles at the top** show your latest **BMI**, **glucose**, **cholesterol** (Total, HDL, LDL) and **uric acid**, each with a status in words (✓ Normal, ! High…). Tap a tile to see that measure's graph, reference range and history.
- **⚖️ Weight & BMI:** log your weight (kg); add your height (cm) once and the app works out your BMI for every weigh-in. The graph shades the healthy weight for your height.
- **🩸 Glucose (mmol/L):** choose **Fasting (8+ hours)** or **Not fasting** for each reading; each uses its own range, and the graph shows one kind at a time.
- **🫀 Cholesterol (mmol/L):** enter Total, HDL and LDL from your lab report (any you have). The graph shows Total, HDL or LDL.
- **🧪 Uric acid (µmol/L).**
- **Reference range** under each graph, with your latest reading marked **You**. HDL and uric acid ranges differ for women and men: set yours in **Height & sex** (it defaults from your household role).
- If you type a number in mg/dL by mistake, the app tells you how to convert it (glucose ÷ 18, cholesterol ÷ 38.7, uric acid × 59.5).
- **Notes are remembered:** a note you type on any reading (e.g. the clinic or lab, "10hr fast") shows up as a chip under Notes on every other reading, so you can tap it instead of typing it again. Notes from readings on the same date come first, handy when adding several results from one lab report.
- Tap any reading in History to edit or delete it. ＋ adds a reading.

| Measure | Normal / healthy | Borderline | High |
|---|---|---|---|
| BMI (Asian cut-offs) | 18.5 – 22.9 | 23.0 – 27.4 overweight (< 18.5 underweight) | 27.5+ obese |
| Glucose, fasting | 3.9 – 6.0 | 6.1 – 6.9 prediabetes range | 7.0+ diabetes range |
| Glucose, not fasting | 3.9 – 7.7 | 7.8 – 11.0 | 11.1+ diabetes range |
| Total cholesterol | < 5.2 | 5.2 – 6.1 | 6.2+ |
| LDL | < 2.6 optimal, 2.6 – 3.3 near optimal | 3.4 – 4.0 | 4.1+ (4.9+ very high) |
| HDL | women 1.2+, men 1.0+ (1.5+ protective) | — | low below that |
| Uric acid | women 140 – 360, men 200 – 420 | — | above that |

Ranges are general guides for adults from Malaysian clinical practice guidelines (uric acid from typical lab ranges). Labs differ slightly, and your doctor may set other targets for you.
- Needs the `health` rule in `firestore.rules`. Paste the updated rules into Firebase once.

**Who changed what:** open any cat record, weight, food entry, date, income or spending to edit it, and the top of the form shows who added it and who last edited it, and when (for example *Last edited by Husband · 5m ago*). The lists themselves stay clean. For grocery items, tap **ⓘ**. **⚙️ → Recent activity** lists recent changes from both of you across all modules.

### ⚙️ Settings menu
The ⚙️ button (top right) opens a menu: **Household**, **Currency**, **Recent activity**, **Refresh app**, **Import records** and **Sign out**. The header greets whoever is signed in ("Good morning / afternoon / evening, …").

**Household**
- **👨‍👩‍🐈 Household** lists everyone in the home: the two of you, each with a role, and every cat (🐱 Cat). Tap a cat to open it.
- Each of you sets **your own role** (Wife, Husband, Partner or Other); the app doesn't let you change the other person's. Roles also show next to your names in Spending.
- Each person appears after they've signed in once.

### 🐱 Cats
- **Cat cards** at the top of Cats: one card per cat in the app's green, with its name and photo. Tap a card to open that cat's page: the card grows into a big photo at the top and the info sheet slides up (on iOS 18 and newer; older phones get a simple zoom and slide). Scroll and the sheet slides up over the photo. ‹ goes back to the Overview and ✎ Edit edits the cat; both stay at the top while you scroll. A photo with a see-through background (a cut-out, e.g. from the iPhone's *lift subject* in Photos) keeps it, and is trimmed to the cat. If the cut-out's bottom is cut off straight (the cat runs off the bottom of the picture), it rises from the bottom edge of its card, and on its page it runs under the info sheet.
- **Profiles** for multiple cats: photo, breed, sex, birthday (age worked out for you), **adopted date**, colour, microchip and notes
- **🩺 Health** on each profile:
  - **FIV/FeLV** result and test date (a profile field; edit it with **Edit**)
  - **Vaccination** status: *1st dose done*, *2nd dose done*, then *Fully vaccinated* after **3 doses** (or a yearly booster), worked out from the vaccination entries in Important dates. Before that it shows the next dose date; once fully vaccinated it shows the **yearly booster**, a year after the last shot unless you entered a different next-due date. The booster also appears in Coming up. You can set the status by hand in **Edit**.
  - **Last deworm** and **last deflea**, with next due dates, taken from Important dates (*Deworm + flea* counts for both).
- **🐾 Overview** (what Cats opens on): a **calendar** of the month at the top, where every day with something scheduled (a next-due date or a planned visit) is highlighted: a dotted green circle for one still to come, filled red if it's overdue. Tap a highlighted day to see what's on; ‹ › changes month. Swipe the calendar left or right (or use ‹ ›) to change month. Below it: Coming up, then the weight section, then a card for each cat with its next due date and current food.
- **Weight on the Overview:** a compact card per cat, all side by side in one row, with its age in weeks and days with you, latest weight and how long ago, gain per day since the weigh-in before, and a badge: *On track*, *Weigh-in due* (kittens after 7 days, adults after 30) or *Slow gain* (a kitten gaining under 10 g a day). For kittens it also shows the weight to expect today (10–15 g a day since the last weigh-in). **Weight over time** puts every cat on one graph: tap a name to hide or show its line. A dashed line marks today, and a shaded fan from each kitten's last weigh-in shows the healthy range ahead.
- **Weight log** with a graph for each cat and the change since the last weigh-in
- On a cat's page, Important dates, Weight and Food each show the **newest 4**; tap **Show all** to see the rest (it folds back when you switch cats)
- **🍽️ Food**: a log of what each cat eats and from which date. Add an entry whenever the food changes; the newest is marked *Now*, and each one shows how long it was given. Entries from the old feeding schedule show up with the date they were added; tap one to set its real date.
- **Important dates** (vaccination 1st / 2nd / 3rd dose or yearly booster, deflea, deworm, vet visit…). A new entry starts on the cat's next vaccine dose. Add a *next due* date and it appears under **Coming up** in the **Overview** 30 days before, and on the calendar. It turns amber 14 days out and red when overdue. Once the next one is done (the 2nd dose after the 1st, the next deworm…), the earlier entry shows **✓ Done** instead of overdue. Older entries saved as plain *Vaccination* are shown as the dose they were.

**Importing records:** ⚙️ → **📥 Import records** takes an import file (`.json`), shows a preview, then saves it under your name. Cats are matched by name, and anything already in the app is skipped, so importing the same file twice is safe. Keep import files out of this repo, because it's public.

### 💸 Spending
- Tabs for **Mine**, **your partner's** and **👫 Both**. Each income or spending entry belongs to one of you; pick **Whose** in the form, which defaults to the tab you're on.
- Month by month: tap the round **＋** (bottom right) to add **spending**, or switch it to **income** in the form, with a category and date
- **Typing amounts:** the amount box opens with the keyboard ready and fills in like a till: typing *1* gives 0.01, *1550* gives 15.50, and ⌫ removes the last digit. The same goes for Budget amounts and the estimated income.
- Income, spent and what's left, plus a breakdown of where the money went by category. **Both** also shows each person's balance.
- **Pockets** (⚙️ → **Pockets**, or **Edit** on the Pockets card): split your money into pockets such as Meal, Selfcare or Clothes. **Main** is always there and is the default. Each income goes *into* a pocket and each spending comes *from* one; the Pockets card shows what's in, spent and left in each for the current budget period, and tapping a pocket shows only its entries. Renaming a pocket keeps its entries; removing one moves them to Main. Each of you has your own pockets.
- **Carry-over:** whatever is left in a pocket at the end of a budget period carries into the next one ("Carried over" on the Pockets card and at the top of the Income list; **Left** includes it). Only leftover money carries: an overspent pocket starts the next period at 0. It's worked out from your entries, so editing an old entry updates the periods after it.
- **Auto-add from Apple Pay** (iPhone, ⚙️ → **Auto-add (Apple Pay)** for the steps): a Shortcuts *Transaction* automation opens `…/Household-Tracker/?spend=<Amount>&at=<Merchant>` whenever you tap your card. The app (signed in, in Safari) adds it to your **Main** pocket for today with a best-guess category from the merchant name, tagged **📲 Apple Pay**. No password is stored in the Shortcut. Only Apple Pay taps can be captured: iOS doesn't let apps read other apps' notifications, so MAE QR / DuitNow payments are still added with ＋.
- **Budget period** (⚙️ → **Budget period**): each of you picks the day your budget month starts, e.g. the **25th** for 25 Oct – 24 Nov, then 25 Nov – 24 Dec and so on (default: the 1st, a calendar month). Your Spending tab shows your own period's dates (and which Budget month it belongs to) and ‹ › moves a period at a time; **Both** counts each person in their own period. You can only change your own.
- Each person is added to the tabs the first time they sign in. Entries from before this change belong to whoever added them.
- **Copy last month's income** with one tap; the currency symbol is set in ⚙️ → **Currency**

### 📒 Budget (private)
Your own monthly budget, ported from *Money Diary*. **Only you can see your budget.** Your husband has his own, and neither of you can open the other's (the database rules enforce this, not just the app).
- **Income comes from 💸 Spending**: each budget month shows your Spending income for the period that *starts* in that month (if your period starts on the 25th, *November* = 25 Nov – 24 Dec), so you only enter income once. *＋ Add income* in Budget saves it into Spending. Budget months show just the month name, and Budget opens on the month you're in now.
- **≈ Estimated income:** before your income for a month arrives, set an estimate (*≈ Set estimated income*, optionally for all later months too) to check your budget. The month shows *Income (estimated)* and the Summary marks it with ≈. Once real income is added in Spending it's used instead, with a note comparing it to the estimate.
- **Month:** balance, income, expenses and *still to pay* (with how many are paid). Tap ○ to mark an expense paid; tap a row to edit it. ＋ adds an expense (amount first, then the item): past items suggest their usual payee and amount. **Installment [N] months** (or tap 3 · 6 · 12 · *Until <last month>*) puts it in N months **counting the month you're adding it to**, e.g. 6 for a loan with 6 payments left: Nov – Apr. Missing months are added for you, months that already have that item are skipped, and the later months start unpaid. Editing an expense offers the same box, to spread an existing bill over N months. Swipe left or right to change month.
- **Summary:** a table of every month (income, expenses, balance, to pay, running savings) with totals; tap a month to open it.
- **More:** add the next month (copies the estimated income and fixed items, unpaid), remove the last month, download or restore a backup (Money Diary backups work too), export CSV, or reset.
- Needs the `budgets` rule in `firestore.rules`. Paste the updated rules into Firebase once.

### 🛒 Grocery
- Items get an **emoji and a section automatically** from their name, in English or Malay (e.g. *telur* → 🥚 Dairy & Eggs, *ayam* → 🍗 Meat & Seafood, *kangkung* → 🥬 Vegetables, *pasir kucing* → 🐾 Pets). The shopping list is grouped by section; anything unknown is 🛒 Other.
- **Swipe an item left to remove it** (with **Undo** for a few seconds). Tap **ⓘ** to see who added it and when, when it ran out or was bought (and by whom), and its expiry.
- Type what ran out and tap **Add**. Today's date is saved automatically.
- Tick an item when it's bought and it moves to **🏠 In stock**, showing who bought it. You can also add items straight to In stock with **＋ Add**.
- Give an in-stock item an optional **expiry date** with **＋ Expiry**, or by tapping the item. From the day before it expires, it shows in **⚠️ Expiring soon** at the top of the Grocery tab, and a red count appears on the Grocery tab button.
- Ran out? Tap the tick on an in-stock item to put it back on the shopping list. To remove something used up or thrown away, tap it and choose **Remove**.

---

## One-time setup (Firebase console)

Open https://console.firebase.google.com and choose **household-tracker-ea124**.

### 1. Turn on username/password sign-in
**Build → Authentication → Get started → Sign-in method → Email/Password → Enable → Save.**

### 2. Create your two accounts
**Authentication → Users → Add user**, twice:

| Username you'll type in the app | Email to enter in Firebase |
|---|---|
| `yourname` | `yourname@household-tracker-ea124.firebaseapp.com` |
| `husbandname` | `husbandname@household-tracker-ea124.firebaseapp.com` |

Pick any usernames you like (lowercase, no spaces) and a strong password for each. The app adds the `@household-tracker-ea124.firebaseapp.com` part for you, so on the login screen you just type `yourname`. No emails are ever sent to these addresses.

### 3. Block anyone else from signing up
**Authentication → Settings → User actions**: **untick "Enable create (sign-up)"** and **"Enable delete"**, then **Save**.
After this, new accounts can only be created by you in the console.

### 4. Create the database
**Build → Firestore Database → Create database → Start in production mode**, then pick a location near you.

### 5. Lock the database to your two accounts
Open `firestore.rules` and replace `USERNAME_1` and `USERNAME_2` with your two usernames from step 2.
Then either:
- copy the whole file into **Firestore Database → Rules** and click **Publish**, or
- run `npx firebase-tools deploy --only firestore:rules` from a computer with Node.js.

Even if someone finds the app's address, they can't sign up (step 3). Even a signed-in account that isn't one of yours can't read or change anything (step 5).

## Putting the app online: GitHub Pages (free, no keys)

`.github/workflows/pages.yml` publishes the `public/` folder to GitHub Pages **every time something is pushed or merged to `main`**. You can also run it by hand: **Actions → Deploy to GitHub Pages → Run workflow**.

The app lives at **https://nurlailiz.github.io/Household-Tracker/**. Open it on both phones and use **Add to Home Screen** to get an app icon.

### One-time setup

1. **Create `main`:** on GitHub, open the branch dropdown, type `main`, and create it. Then make it the default branch under **Settings → General → Default branch**.
2. **Turn on Pages:** go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
3. **Allow sign-in from GitHub Pages:** in the Firebase console, go to **Authentication → Settings → Authorized domains → Add domain** and enter `nurlailiz.github.io`.
4. **Publish the database rules** (setup step 5): paste `firestore.rules` into **Firestore Database → Rules → Publish**.
   GitHub Pages only hosts the app; it doesn't touch Firebase. So whenever you change `firestore.rules`, paste it into the console again.

To try it on your own computer, run `npm start` and open http://localhost:3000. It uses the same live database.

## Version

The app's version shows at the bottom of every screen (e.g. **V1.0**). It's set in `public/version.js` and goes up by 0.1 with every change (1.0 → 1.1 → … → 1.9 → 2.0). If the number at the bottom hasn't changed after an update, your phone is still using a saved older copy. Open **⚙️** and look at **Refresh app**: it's greyed out ("up to date") when you have the newest version, and says **Update to V…** when there's a newer one. Tapping it downloads fresh copies of the app's files and reloads (your data isn't affected).

## Files

- `public/`: the app (plain HTML/CSS/JS, no build step)
  - `version.js`: the version number shown at the bottom of the app
  - `firebase-config.js`: your Firebase project config. These values are public by design; security comes from steps 3 and 5.
  - `app.js`: the screens plus Firestore sync and sign-in
- `firestore.rules`: who may read and write data
- `firebase.json`, `.firebaserc`: Firebase CLI settings (only needed if you deploy rules from the command line)
- `.github/workflows/pages.yml`: automatic deploy to GitHub Pages
- `serve.js`: tiny local web server for `npm start`
