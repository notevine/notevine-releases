# Privacy policy

Last updated: 2026-12-10. Applies to Notevine for Android, alpha 0.9.5 and later.

Notevine is a note-taking app. Your notebooks belong to you. The app has no account system, no ads and no crash reporting service. Apart from an anonymous user count, which you can turn off, I receive nothing from your tablet unless you send it yourself, for example in a bug report, or you turn on Share usage summary.

## What stays on your tablet

- **Notebooks, recordings, images and settings.** They are stored in Notevine's private storage. If you choose a folder during setup, Notevine also saves a copy of each notebook there.
- **Handwriting search.** Recognition runs on the tablet. The recognition model is downloaded from Google once, when you turn it on. Notevine reads text and handwriting with Google's ML Kit. ML Kit sends Google technical data, such as the tablet model, Android version, app version, a per-installation identifier, speed and error codes. It does not send your notes, pictures or the text it finds.
- **Microphone.** Notevine uses the microphone while you record audio, and when you use voice input on an AI assistant website in the sidebar. Recordings stay on the tablet unless you share them. Voice input goes to that assistant's service, as described below.
- **Pictures for AI assistants.** A picture prepared for ChatGPT, Claude or Gemini stays in a private app folder. Notevine keeps one picture at a time, for one provider. It deletes the picture when you remove it, attach it, change provider, after 10 minutes and at the next app start.
- **Diagnostics.** Notevine keeps a small log of crashes and slow moments on the tablet. It holds no notebook content. You can save it as a file from Settings, and it leaves the tablet only if you attach it to a report. Read it before you attach it.

## Features that use the internet

Each of these is optional, except the daily update check and the user count, which you can turn off. Nothing else is sent until you turn the feature on or use it.

| Feature | What is sent, and to whom |
|---|---|
| Canvas LMS | Notevine connects to your school's Canvas site with the access you give it. Your Canvas token is stored encrypted on the tablet. |
| AI assistants in the sidebar | Notevine sends a picture only when you tap Attach or Use, or when you drop a file from the Files panel onto the sidebar. A picture can show your notes. It goes to the ChatGPT, Claude or Gemini website you chose, under that service's own privacy policy. What you type or say on that website goes to that service. |
| Web videos | When you add or play a YouTube, Vimeo, Dailymotion, Loom, Streamable or TED video, the tablet loads it from that service. YouTube videos use the privacy-enhanced youtube-nocookie.com player. |
| Websites | When you add or open a website in a notebook, the tablet loads that site, as a browser does. The site sees your IP address and can set cookies, which Notevine keeps apart from other sites you use in the app. Words you type instead of an address go to DuckDuckGo. You can clear website data in Settings. |
| 3D model search | When you type a name in the 3D model search, Notevine sends that text to PubChem, a public US chemistry database, to find molecules. A word read from your handwriting is sent only when you tap Search PubChem. Imported models stay on the tablet. |
| Document scanner | Scanning uses Google Play services on the tablet. |
| Update check | Once a day, Notevine reads a small public file from GitHub to see if a newer version exists. GitHub receives your IP address and the app version, as with any web request. You can turn this off in Settings, Help and about. Updates download from GitHub only when you tap Download. |
| User count | On by default. Notevine sends the app version and the week date once per install and once per week in which you open the app, so I can count users. See User count below. |
| Share usage summary | Off until you turn it on. Notevine sends your tablet's model, processor, memory, screen resolution and Android version once, and again after an Android update, then a weekly list of the features and file formats you used. See Share usage summary below. |
| Bug reports and feedback | These open a form on GitHub in your browser. The link carries the app version, the Android version and the tablet model, so GitHub receives them when the form opens, before you submit anything. You can edit or remove them in the form. Reports on GitHub are public, so do not include private information. |

## Share usage summary

This option is off until you turn it on. Notevine asks once, during setup or after the update that adds it. You can change your choice at any time in Settings, Help and about.

When it is on, Notevine sends:

- Once, and again after an Android update: your tablet's manufacturer, model, processor, memory, screen resolution and Android version.
- After each week in which you opened a notebook: which features and file formats you used at least once that week. The list uses fixed names such as PDF or Infinite Canvas, with no counts or times.
- A random receipt number with each report, so a retry is not counted twice.

Notevine never sends your notes or notebook contents, filenames, file paths, links, school or assistant details, account IDs, serial numbers or advertising IDs. It does not create an install ID. What is shared, in the same place in Settings, shows your tablet details and this week's summary before anything is sent.

Reports are sent only while Notevine is open and online, never in the background. They go to a server I run on Cloudflare Workers with a Cloudflare D1 database. The server adds each report to weekly totals and does not keep the report itself or your IP address. It keeps receipt numbers for 400 days and weekly totals for 26 weeks. Cloudflare, as the host, sees connection details such as your IP address when a report arrives.

When you turn it off, Notevine deletes reports it has not sent and stops recording. A report already being sent at that moment can still arrive. Notevine keeps one random receipt number so your tablet is not counted twice if you turn it on again. Totals already received are pooled with other reports and cannot be separated by person.

## User count

This is on by default. It lets me count how many people install and open Notevine. Turn it off in Settings, Help and about, with Count me in user totals.

While it is on, Notevine sends:

- Once per install: the app version number and the current week date.
- Once per UTC week in which you open the app: the app version number and the current week date.
- A new random receipt number with each report, so a retry is not counted twice.

It never sends your notes, filenames, tablet model, account details or an install ID. Reports go to the same server as Share usage summary, are sent only while Notevine is open and online, and are added to totals per app version. When you turn it off, Notevine deletes count reports it has not sent. A report already being sent at that moment can still arrive.

## Your control

- Delete a notebook, then empty the Bin, to remove it from the tablet. Deleted recordings are removed with their notebook.
- Uninstalling Notevine removes its private storage. Copies in a folder you chose stay there.

## Data Collection

Apart from the user count, which you can turn off, and Share usage summary, which you turn on yourself, Notevine does not collect information from anyone.

## Changes and contact

Changes to this policy appear in this file and in the release notes. For questions, open an issue in this repository: https://github.com/notevine/notevine-releases/issues
