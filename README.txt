PRESEN - installable attendance tracker (PWA)
=============================================

FOLDER CONTENTS
  index.html, manifest.json, sw.js, README.txt
  icons/icon-192.png, icons/icon-512.png, icons/icon-512-maskable.png

STEP 1 - SAVE YOUR EXISTING DATA FIRST (important)
Your current data lives in the browser storage of the old address (file://...).
A new website address (github.io) has its own empty storage, so data will NOT
appear automatically. Move it like this:
  1. Open your OLD PRESEN.html as you always do.
  2. Go to Settings -> Data -> tap "Export JSON".
  3. Tap the text box, Select all, Copy. Paste it into a note / Keep / WhatsApp-to-self.
  4. After PRESEN is installed from GitHub: Settings -> Data -> "Import",
     paste the JSON, confirm. Done.

STEP 2 - UPLOAD TO GITHUB (Android, browser)
  1. Extract the ZIP on your phone (Files app -> tap the ZIP -> Extract).
  2. In Chrome open github.com, log in, tap "+" -> "New repository".
     Name it e.g. presen, set Public, tap Create repository.
  3. Tap "uploading an existing file". Use Desktop site mode if the option is hidden.
  4. Upload index.html, manifest.json, sw.js and README.txt.
  5. The icons must stay inside a folder called icons. Easiest way: in the repo tap
     "Add file" -> "Create new file", type  icons/readme.txt  as the name, add any text,
     commit. Then open the new icons folder -> "Add file" -> "Upload files" and
     upload the three PNGs. (On a PC you can simply drag the whole folder in.)
  6. Tap "Commit changes".

STEP 3 - ENABLE GITHUB PAGES
  1. In the repository: Settings -> Pages.
  2. Source: "Deploy from a branch". Branch: main, folder: / (root). Save.
  3. Wait 1-2 minutes. Your address will be:
        https://YOUR-USERNAME.github.io/presen/

STEP 4 - INSTALL ON ANDROID
  1. Open that address in Chrome and let it fully load once (online).
  2. Chrome menu (three dots) -> "Install app" or "Add to Home screen" -> Install.
  3. Launch PRESEN from the home screen. It works offline after the first visit.

UPDATING LATER
  Replace index.html on GitHub, and in sw.js change CACHE = 'presen-v1' to 'presen-v2'
  so phones fetch the new version. Attendance data is never deleted by updates.

NOTES
  - Data is stored in localStorage key "presen", unchanged.
  - Clearing Chrome site data or uninstalling can erase it; export a JSON backup regularly.
  - Fonts load from Google Fonts when online; offline the app uses fallback fonts.
