NEXUS: OFFLINE iPAD VERSION
How to put it online once, install it on your iPad, and move your data across.
Everything below can be done on the iPad. No Mac needed.


WHAT'S IN THIS FOLDER
  index.html, sw.js, manifest.webmanifest   the app
  icon-180.png, icon-192.png, icon-512.png   home-screen icons
  nexus-logo.webp                            the logo
  jspdf.umd.min.js, jspdf.plugin.autotable.min.js,
  xlsx.full.min.js, jszip.min.js             libraries for PDF, FileMaker and backup files
  THIRD-PARTY-LICENSES.txt                   licences for those libraries
  README.txt                                 this guide

Upload every file. Keep the names exactly as they are.


STEP 1: UNZIP ON THE iPAD
  1. Save "nexus-offline.zip" to the Files app.
  2. Tap it once in Files. It unzips into a folder called "nexus-offline".


STEP 2: PUT IT ONLINE WITH GITHUB PAGES (FREE)
  1. In Safari, go to github.com and create a free account.
  2. Tap the + menu > New repository.
     Name: nexus
     Visibility: Public (only the app's code is public; your shots,
       crew and media never leave your iPad)
     Tick "Add a README file", then tap Create repository.
  3. In the new repository tap Add file > Upload files > choose your files.
     Open the "nexus-offline" folder in Files, select all of its files,
     and add them. Tap Commit changes.
  4. Tap Settings > Pages. Under "Build and deployment" set
     Source: Deploy from a branch, Branch: main, Folder: / (root). Tap Save.
  5. Wait a minute or two and refresh. The Pages screen shows your link:
     https://YOUR-USERNAME.github.io/nexus/

Any other free static host works too (Netlify, Cloudflare Pages). It just
needs to serve these files over https.


STEP 3: INSTALL ON THE iPAD
  1. Open your link in Safari.
  2. Tap the Share button > Add to Home Screen > Add.
  3. Open Nexus from its new icon while you still have a connection. It
     saves itself to the iPad on that first launch.
  4. Test it: turn on Airplane Mode and open Nexus from the icon. It
     should open normally.

  Always use Nexus from the Home Screen icon, not from a Safari tab.
  Safari can clear a tab's data after a week without a visit; the
  Home Screen app keeps its data.
  Don't delete the Home Screen icon: that also deletes the data stored in it.


STEP 4: MOVE YOUR DATA FROM THE ONLINE VERSION
  1. Open the online Nexus (your claude.ai link).
  2. For each production: pick it in the Production menu, then
     Report and Export > Download Full Backup. Save the .zip to Files.
  3. In the iPad app: Productions > Restore a Backup > pick that .zip.
     Each restore becomes a new production ("… (restored)"), with its
     photos and videos. Rename it in the Productions tab if you like.
  4. When you're happy, delete "Night Ferry (Sample)" from the
     Productions tab.


BACKUPS
  Productions tab > Backup Reminder sets how often you're reminded
  (every 1-12 hours, once a day, after every 10 new shots, or off).
  When a backup is due and the iPad is online, a green bar appears at the
  top. Tap Back Up Now and choose where it goes:
    - Save to Files > iCloud Drive: best for backups that include video.
    - Mail: fine for small backups. Email services limit attachment size
      (Gmail's limit is 25 MB), so backups with video usually won't send.
  "Later" hides the reminder for an hour.
  Nexus can't run in the background, so the reminder appears while the
  app is open. If a backup came due while it was closed, you'll see the
  bar the next time you open it with a connection.

  To restore: Productions > Restore a Backup. It always creates new
  productions and never overwrites what's there.


UPDATES
  When you get a new version, upload the changed files to the same
  repository (Add file > Upload files; same names replace the old ones).
  The next time Nexus opens with a connection it downloads the update in
  the background; close and reopen it to use the new version. Your data
  isn't touched by updates.


CHECKING IT
  The Self-Test tab runs the app's automatic checks. Once Nexus is
  installed to the Home Screen and has opened once online, all checks
  should pass.
