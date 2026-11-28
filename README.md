# Pay Period — setup

Four files. They must stay together in the same folder: `index.html`, `sw.js`, `manifest.webmanifest`, `icon.png`.

## Put it online (once, ~5 minutes)

Offline mode needs an HTTPS address. Both options below are free and permanent.

### Netlify Drop — fastest, no account needed to start
1. Go to **app.netlify.com/drop** on a computer.
2. Drag the folder containing all four files onto the page.
3. You get a URL like `https://something-random.netlify.app`. That's your app.
4. Make a free account when prompted so the site doesn't expire.

### GitHub Pages — free, and you own the repo
1. On GitHub, tap **+** then **New repository**. Name it `pay-period`, set it to **Public** (free Pages needs that; the app holds no data, yours stays on your phone), turn on **Add a README**, and create it.
2. Upload the five files (`index.html`, `sw.js`, `manifest.webmanifest`, `icon.png`, `README.md`) to the root: **Add file → Upload files**, then **Commit changes**.
3. **Settings → Pages**. Under "Build and deployment" set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, then Save.
4. Live at `https://yourusername.github.io/pay-period/` within about 10 minutes of each push.
5. Open that URL in Safari and **Add to Home Screen** again. Your old Netlify copy and this one are separate apps with separate storage, so **Export backup** from the old one first and **Restore backup** in the new one.

## Install on your iPhone
1. Open the URL in **Safari** (not Chrome — only Safari can install to the home screen on iOS).
2. Tap the Share button, then **Add to Home Screen**.
3. Open it from the icon. No address bar, no tabs — it behaves like any other app.

After the first open, it works with no signal at all.

## How it tracks

Everything runs on **calendar months**, so rent, utilities and insurance line up with when they actually leave your account.

Your pay is still biweekly, so the app works out which paydays fall inside each month - usually 2, but twice a year 3. It shows the real total for that month rather than an average, and marks paydays with a green line under the runway strip.

The Pay tab estimates each cheque separately: pick a payday, enter the hours, and it applies to that cheque only.

## Importing statements

Log tab -> **Import a statement**.

Get your CSV first:
- **RBC** - Online Banking, open the account, *Download Transactions*, choose CSV.
- **Amex** - amex.ca or the app, Statements & Activity, *Download*, choose CSV/Excel.

Drop the file in. Everything is auto-sorted into categories, and card payments, payroll deposits and internal transfers are left out so nothing gets counted twice. Check the categories on the review screen before adding - any correction you make is remembered for that merchant from then on.

**On a phone, pasting is usually easier.** Open your statement, select the transaction rows, copy, and paste into the box on the import screen. It reads tab-separated, comma-separated and space-separated rows, handles dollar signs and comma thousands separators, and works out which column is the date, the merchant and the amount on its own.

If the file picker shows your CSV greyed out, that's an iOS quirk with how it types CSV files — use the paste box instead.

## Savings

**Move to savings** records money you have set aside, and it comes out of your spending figure for the month.

Tap the **Savings** heading to expand the list of deposits for that month. Each one has an X to remove it, which puts the money straight back into your available balance. Anything larger than a full month's pay asks for confirmation first.

## Savings goals

Set these up in **Setup -> Savings goals**: a name, a target amount, and an optional target date.

On the Now tab, tap a goal to expand it. You can add money straight to that goal, and see or remove every deposit made toward it. Progress is tracked across every month since the goal was created — a trip you save for over a year keeps its full running total no matter which month you're looking at.

Set a target date and the app works out the monthly pace needed to get there. Money you move to general savings without picking a goal shows up under **General savings** once there is at least one deposit.

## Recurring bills

Set them up in **Setup -> Recurring bills**: name, amount, day of the month, and which category it belongs to. Rent, insurance, hydro, gas, phone, internet, the student loan and your subscriptions are already filled in from your statements - adjust the amounts to match.

The whole month's bills are reserved from day one, so your daily spending figure only ever reflects money that is genuinely free. The Now tab lists them with the outstanding total.

A bill ticks off by itself when a transaction appears in the same category for close to the right amount, so importing a statement settles most of them automatically. You can also tap the circle to mark one paid by hand, which records the transaction for you - tap again to undo.

## Seeing what is in a category

On the **Now** tab, tap any category row to expand it. It lists every transaction in that category for the month you are viewing, newest first, and you can delete any of them from there. Tap the row again to collapse it. Several can be open at once.

## Fixing and editing
Tap any transaction, in a category dropdown on Now or in the Log, to change its amount, merchant, date or category, mark it as fronted, or delete it. Re-categorising an imported purchase teaches the merchant rule.

## Importing the same period twice
Rows that match something you already logged (same amount, within a few days, same merchant or same date) are flagged "already logged" and left unchecked, so overlapping statements don't double count. A row that matches a bill you ticked by hand is flagged too. Tick the box if it really is a separate purchase.

## Recent months and holiday pay
The bottom of Now shows the last six months of spending against income, plus the biggest category changes since last month. The bottom of Pay lists the next Ontario public holidays and which cheque each is paid on, based on your pay date falling about six days after a period closes. Holiday hours go in Stat Hol, or Stat Worked at 1.5x if you work them.

## Backdating and older statements

Dates come from the file and are used exactly as written. Formats handled: `2026-08-08`, `08/08/2026`, `08 Aug 2026`, `Aug 8, 2026`, and month/day with no year at all — importing a June statement in August files those transactions under June, not today.

Every row on the review screen has its own date field, so you can correct anything the file got wrong before adding.

After an import the app jumps to the month those transactions belong to. Use the arrows either side of the month name to move between months at any time; **Back to this month** returns you to the present. Past months show what you actually spent rather than a daily allowance.

Got an import wrong? **Undo last import** in the Log tab removes that whole batch in one tap.

## Where your data lives
Everything stays in Safari's storage on your phone. Nothing is uploaded and nothing leaves the device. The app asks the browser to protect that storage from automatic clearing; **Setup → Your data** shows whether it was granted.

The trade-off: if you delete the app and clear website data, or switch phones, the data goes with it. **Export backup** opens the iPhone share sheet, so you can save the file straight to Files or iCloud Drive. The Now tab reminds you when it has been two weeks since your last backup (or you have never made one) and you can snooze it for a week. **Restore backup** reads it straight back.

## If the app looks out of date

The build number is at the bottom of the **Setup** tab. It should read **v13 · monthly**. If it doesn't, tap **Check for update** just above it — that clears the cache and reloads.

Still stuck? Delete the icon from your home screen, reopen the URL in Safari, and Add to Home Screen again.

## Updating it later
Replace the files at the same URL and bump `VERSION` at the top of `sw.js` (`v13` → `v14`).

The app page itself is now fetched network-first, so a re-upload is picked up on the next open when you have signal. Static files still come from cache, which is why the version bump matters.
