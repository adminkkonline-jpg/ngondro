# Ngöndro Log

A phone app for logging Dudjom Tersar concise ngöndro accumulations after you practice. It works on iPhone and Android, works offline, and can save your numbers to your own Google Sheet. It is not in any app store.

It does not contain the practice text. Use the copy you received from your teacher or sangha.

There are three ways to get it:

- **A. Use a link someone gave you.** Do parts 2 and 3 below.
- **B. Host your own copy of these files.** Do parts 1, 2 and 3.
- **C. Have Claude build your own version.** Use the prompt at the end, then do parts 1, 2 and 3.

## 1. Put the app online (free, about 10 minutes)

1. Make a free account at github.com.
2. Create a new repository named `ngondro`. Set it to **Public**.
3. Choose **uploading an existing file**. Drag in all the files from this folder (not the folder itself), then choose **Commit changes**.
4. Open **Settings**, then **Pages**. Under "Branch" pick **main**, then **Save**.
5. After a minute or two your app is at `https://YOUR-USERNAME.github.io/ngondro/`.

The page is public, but it holds none of your numbers. Never put your Google Sheet link in these files.

## 2. Put it on your phone

Open the app's link on your phone.

- **iPhone:** in Safari, tap Share, then **Add to Home Screen**.
- **Android:** in Chrome, open the menu, then **Add to Home screen** or **Install app**.

Open it from the new icon *before* you log anything or change settings. On iPhone, the icon and Safari keep separate data.

The starting targets are 110,000 each for the combined refuge, bodhisattva vow and prostrations; mandala offering; Vajrasattva hundred-syllable mantra; and Vajra Guru mantra. A fifth, optional counter tracks 1,200,000 Vajra Guru mantras. If you aren't doing it, remove it in Settings. Its total automatically includes the ngöndro Vajra Guru count, so count each mantra in only one of the two.

**Each mala of 108 beads counts as 100 by default.** If your lama instructs you to count it as 108, change it in Settings.

After practice, open a practice, enter how many malas you completed, and tap **Add to log**. Only full malas count, so there is no way to log a partial one. You can choose an earlier date, and edit any past day.

In **Settings** you can:

- set each target to the number your teacher gave you
- enter what you completed before using the app
- rename, reorder, add or remove practices
- change a mala from 100 to 108

## 3. Connect your Google Sheet (optional, on a computer)

Each person makes their own Sheet, so numbers are never mixed.

1. Create a new Google Sheet.
2. Choose **Extensions**, then **Apps Script**.
3. Delete what is there. Paste in everything from `google-sheet-script.txt`, then save.
4. Choose **Deploy**, then **New deployment**. Click the gear and pick **Web app**.
5. Set **Execute as** to **Me** and **Who has access** to plain **Anyone**. Don't pick "Anyone with Google account", because the app won't be able to connect. Choose **Deploy**.
6. Choose **Authorize access** and pick your Google account. Google may warn that it hasn't verified the app, because this is your own private script. Choose **Advanced**, then **Go to Untitled project (unsafe)**, and allow access. It should ask only for the spreadsheet the script is installed in.
7. Copy the **Web app** link, which ends in `/exec`, and send it to your phone.
8. In the app, open **Settings**, paste the link, and tap **Connect**.

The Sheet gets a **Totals** tab, with the total, target and remaining count for every practice, and a separate tab for each practice with one row per day.

Good to know:

- **Keep the `/exec` link private.** Anyone who has it can read and change your counts.
- Make corrections in the app, not in the Sheet. The app doesn't pick up edits made in the Sheet.
- You can add your own notes in the columns to the right on a practice's tab.
- Counts made offline are sent the next time the app is open with a connection.
- Use one phone per Sheet. Two phones counting the same practice on the same day would replace each other's number.
- On a new phone, connect the same link and your counts come back.
- If you don't connect a Sheet, your counts exist only on that phone.
- Some work or school Google accounts don't allow "Anyone". Use a personal account.

## Build your own version with Claude

Paste this into Claude and change anything you like. If you have the files from this folder, attach `index.html` and `google-sheet-script.txt` too and say "start from these."

```text
Build me a phone app for logging Dudjom Tersar concise ngöndro accumulations.
I enter my numbers after practice, so it is a log, not a tap or bead counter.
It will not go in an app store. I will host it on GitHub Pages and add it to my
phone's home screen, so make it an installable web app that works offline on
iPhone and Android. Use plain HTML, CSS and JavaScript with no build step and
no outside libraries.

Do not include the practice text. I have my own copy.

Practices and targets (all editable in the app; 0 means no target):
- Refuge, bodhisattva vow and prostrations, done together as one count: 110,000
- Mandala offering: 110,000
- Vajrasattva hundred-syllable mantra: 110,000
- Vajra Guru mantra (ngöndro): 110,000
- Optional: 1,200,000 Vajra Guru mantras: a separate counter, labeled optional and
  removable, whose total also includes the ngöndro Vajra Guru count

Screens:
1. A list of practices with total, target, progress and today's count.
2. A log screen for each practice. I enter completed malas (whole numbers
   only; a partial mala doesn't count) and a date that defaults to today. Show total, remaining and today, plus a
   list of past days I can edit. Include undo.
3. Settings: name, target and "done before this app" for each practice; add,
   remove and reorder; how a mala counts; and the Google Sheet connection.

Malas: each mala of 108 beads counts as 100 by default, and the app should say so
where I enter malas. Settings can change it to 108 if my lama instructs it.

Google Sheet:
- Give me a Google Apps Script to paste into my own Sheet and deploy as a web
  app (Execute as: Me, Access: Anyone, not "Anyone with
  Google account"). Limit it to that one spreadsheet.
- A "Totals" tab with total, target and remaining for every practice, and a separate
  tab for each practice with one row per day.
- Send the day's full count and replace the existing row, so a repeated send
  never counts twice. Post as text/plain so the browser allows it.
- Save on the phone first. If offline, send later.
- When connecting, load what is already in the Sheet before saving anything, so
  a new phone restores old counts and doesn't overwrite them.
- I enter the web app link in Settings. Never put it in the code.

Make it calm and easy to read in a dim room, with light and dark modes and large
buttons. Test the logging, undo, offline and restore behavior. Then give me all
the files, including icons, with step-by-step setup instructions for a beginner.
```
