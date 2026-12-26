# Privacy Policy for Infinite Reader

**Last updated: December 24, 2026**

This Privacy Policy describes how the "Infinite Reader" application ("the App"), previously named "EPUB/PDF Reader: Offline TTS", handles user data.

**In short**

- Your books, audiobooks, notes and reading activity stay on your device, unless you turn on Cloud Sync. Then what you choose to sync goes to **your own Google Drive**.
- The developer does **not** run any servers and never receives your personal information, books, audio, notes or reading activity.
- Turning an audiobook into text happens **entirely on your device**. The audio and the text are never sent to the developer, to the maker of the speech recognition model, or to any online service.
- There are no ads, and the developer does not track you.
- The App uses a Google component (ML Kit) for translation. It works on your device, but sends Google some technical information about how the component performs. See **Google ML Kit** below.

The App is free, with an optional one-time paid upgrade (**Pro**) sold through Google Play. Reading and listening work offline. The features that use the internet are listed below.

---

## File Access

The App opens only the files and folders you choose, using Android's own file picker, or files you open in it through the device's "Open with" option.

- **Books:** EPUB, PDF, TXT and Word (DOCX) files. Imported books are copied into the App's storage on your device. Word documents are converted to EPUB on your device.
- **Audiobooks:** audio files you choose. You decide whether the App plays them from where they are, copies them into the App, or moves them into the App. The original audio files are deleted only if you choose to move them.
- **Folders:** if you choose a folder, the App looks through that folder for files it can import. It cannot see folders you did not choose.

---

## How the App Works

With the books and audiobooks you import, the App lets you:

- Read, and listen using your device's Text-to-Speech engine
- Listen to audiobooks, connect an audiobook to its ebook and read along, or show an audiobook's text
- Customize themes, fonts, and how words are read aloud
- Add highlights, notes, bookmarks and tags, and search in your books
- Look up words in downloaded dictionaries, and translate text
- Convert between PDF and EPUB

All of this happens on your device.

---

## Audiobooks and Speech Recognition

**Read along** and **Show text** turn the speech in your audiobook into text, so the App can follow the words or show them on the screen.

**It runs only on your device**
- The App uses a speech recognition model made by NVIDIA (Parakeet TDT-CTC 110M). The model is a file that is downloaded to your device and works there without the internet.
- Your audio and the text made from it are **never sent** to NVIDIA, Hugging Face, the developer or any other speech service. They are not used to train any model.
- The App processes only the audiobook files you import. It does **not** use the microphone, does **not** ask for microphone permission, and does **not** record anything.

**Downloading the model**
- The model (about 132 MB) is downloaded once, only after you choose to use one of these features and agree to the download.
- It is downloaded from Hugging Face (huggingface.co), a website that hosts such models. It is an ordinary file download: the App sends no audio, no text, and no information about you or your books. Like any website, Hugging Face can see your device's IP address and basic technical request information, and handles it under its own [privacy policy](https://huggingface.co/privacy).
- NVIDIA receives nothing from the App.

**Where the text is kept**
- The text, with the times of the words, is saved on your device so it doesn't have to be made again. It is deleted when you delete the audiobook from the App.
- If you turn on Cloud Sync for an audiobook, this text is also stored in your own Google Drive (see **Cloud Sync**).

---

## Optional Downloads

The App downloads the following only when you use the feature.

**Dictionaries**
- When you open the Dictionaries page, the App downloads the list of available dictionaries (at most once a day) from a file hosted on GitHub.
- When you choose to download a dictionary, the App downloads the file from the address given in that list.
- Dictionaries then work offline. Your word lookups and lookup history stay on your device, unless you choose to search a word on Google (see **Sharing with Other Apps**).

**Fonts**
- If you browse or download fonts from Google Fonts, the App downloads the font list, small previews, and the fonts you select from Google's servers.
- Downloaded fonts then work offline.

**Translation languages**
- The first time you use a language, you choose to download it (about 30 MB) from Google's servers. Translation then works offline.

**Speech recognition model**
- See **Audiobooks and Speech Recognition** above.

**What is sent:** these are ordinary file requests. The App does not send your books, your audio, your reading activity, your lookups, or the text you translate. As with any internet connection, the servers you connect to (GitHub, Google, Hugging Face) can see your device's IP address and basic technical request information. They handle this under their own privacy policies.

---

## Google ML Kit

Translation is done on your device by Google ML Kit. **The text you translate, and the translation, are not sent to Google or to anyone else.**

ML Kit itself sends Google technical information, which Google uses for diagnostics and usage analytics:

- Device information, such as manufacturer, model and Android version
- The App's package name and version
- An identifier for this installation of the App, which according to Google is not intended to identify you or your device
- Technical information about its use, such as speed, the size of the input and output, events such as language downloads, error codes, and the languages chosen for translation

This information is sent encrypted and goes to Google, not to the developer. According to Google, ML Kit does not pass it on to third parties. For details, see [Google's ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure), the [ML Kit terms](https://developers.google.com/ml-kit/terms) and [Google's Privacy Policy](https://policies.google.com/privacy).

---

## Cloud Sync (optional, Pro)

Cloud Sync keeps your books and reading progress the same across your devices. It is **off** until you sign in and set it up, and you can stop it at any time.

**Signing in**
- You sign in with your Google account through Google Sign-In.
- The App keeps your Google account's email address, name and profile picture link **on your device only**, so you stay signed in until you sign out or uninstall the App. This information is never sent to the developer.

**Permissions requested from Google**
The App asks for only two Google Drive permissions:
- **Its own private app folder** (`drive.appdata`): a hidden folder in your Google Drive that only this App can see. It does not appear among your Drive files.
- **Files the App itself creates** (`drive.file`): the App cannot see or change any other file in your Drive.

**What is stored in your Google Drive**
Only what you choose to sync, all inside the App's private folder:
- **Book files** you choose to sync (EPUB, PDF, TXT, and the original of Word documents), labeled with their title, author and format
- **For each synced book:** its title, author and format, your reading position and progress, whether it's finished, and your highlights (including the highlighted text and your notes) and bookmarks (including a short piece of the text and your notes)
- **For each synced audiobook:** its title, author, narrator, chapters and cover; the names, lengths and sizes of its audio files; your place and speed; which ebook it is connected to; and the text made from it by speech recognition. **The audio files themselves are not uploaded.**
- **For each device that syncs:** a randomly generated device ID (not your device's real ID), the platform ("android"), and when it last synced
- **Small marker files** recording which books you removed from the cloud, and when

You choose how each book syncs: with its file, with only its reading data, or not at all. Audiobooks sync without their audio, or not at all.

**Where the data goes**
- Your data goes directly between your device and **your own Google Drive**. It never passes through, and is never stored on, any server run by the developer. The developer cannot access it.
- Google stores this data under your Google account, subject to Google's Privacy Policy.

**Removing your data**
- In the App (Cloud Sync → each book), you can remove only a book's file, or a book or audiobook with all its data, from your Drive.
- **Delete everything** (Cloud Sync → Account) deletes all books, audiobook data and reading data the App saved in your Google Drive, signs you out, and revokes the App's access to your Google account. Only a small marker with the date stays, which tells your other devices to stop syncing. The books on your devices stay.
- You can also remove the App's access at any time from your Google Account (Security → Third-party apps & services), and delete all its hidden data, including that marker, from Google Drive (Settings → Manage apps → this App → Delete hidden app data).
- Signing out or uninstalling the App does **not** delete what is already in your Drive. Use one of the options above to delete it.

**Google API Services**
The App's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Data from your Google Drive is used only to provide Cloud Sync to you. It is not used for advertising, not used to train AI models, not sold, not shared with anyone, and not read by humans.

---

## Paid Features (Pro)

The App is free to use. Some features are part of an optional paid upgrade, **Pro**: a one-time, lifetime purchase (no subscription). Pro currently includes:

- Cloud Sync across your devices
- Converting PDF books to EPUB
- Converting EPUB books to PDF
- Read along and Show text for all your audiobooks (each can be used with one audiobook for free)

Which audiobook you used for free is remembered on your device only.

**How purchases work**
- Pro is bought through **Google Play Billing**. Payment, payment details and receipts are handled entirely by Google Play under Google's Privacy Policy. The App and the developer never see your card or payment details.
- The App receives only a confirmation from Google Play that your Google Play account owns Pro, and remembers this on the device so Pro also works offline.
- When the App starts, it asks Google Play which purchases your Play account owns, so Pro is restored automatically on a new device or after reinstalling.
- The developer receives the purchase records Google Play provides to all app developers (such as order details and country). These are used only to manage purchases and refunds, never for advertising or tracking.
- Refunds are handled through Google Play.

The App contains no advertising and no ad SDKs. Apart from the features it unlocks, buying Pro does not change how your data is handled.

---

## Sharing with Other Apps

Some actions hand content to another app on your device, only when you choose them:

- **Translate in another app / look up in a dictionary app:** the text you selected is passed to the app you pick.
- **Search a word on Google:** the word is opened as a Google search in your browser, so Google receives that word.
- **Share:** the book or text you share is passed to the app you pick.
- **Links:** tapping a web link inside a book, or the links on the App's About page, opens it in your browser or email app.

What happens after that is handled by that app and its own privacy policy.

---

## Ratings and Reviews

The App may ask you to rate it. Ratings and reviews are handled entirely by Google Play.

---

## Text-to-Speech

Text-to-Speech is provided by the Text-to-Speech engine on your device. The App passes the text being read to that engine. The App itself does not send book content anywhere.

The engine, its voices and its language data are managed by your device and the maker of the engine, not by the App. Some engines offer voices that use the internet. If you choose such a voice, the engine may send the text being read to its maker, under that maker's privacy policy.

---

## Device Backup

Android may include the App's data (such as settings, your library and imported books) in your device's own backup to your Google account, if backup is turned on in your device settings. This backup is made and managed by Android and Google, not by the App, and you can turn it off in your device settings.

---

## Data Collection

The developer does **NOT** collect:

- Personal information
- Account information
- Usage analytics
- Book content or audiobooks
- Text made from audiobooks
- Highlights, notes or reading activity
- Dictionary lookups or translations
- Voice or microphone recordings

The App contains no advertising SDKs, and the developer does not use any analytics service. The Google ML Kit component sends technical information to Google, as described under **Google ML Kit**. Payment information for Pro is handled only by Google Play (see **Paid Features**).

Data the App keeps on your device, or puts in your own Google Drive when you use Cloud Sync, stays under your control and is never sent to the developer.

---

## Data Sharing

The developer does not sell your data or share it with third parties. Data you sync goes only to your own Google Drive, at your request. The servers you download from, and Google ML Kit, receive only the technical information described above.

---

## Keeping and Deleting Data

Data on your device is kept until you delete it in the App, clear the App's data, or uninstall the App. Audio files the App plays from their own place are not deleted when you uninstall it. To delete data from your Google Drive, see **Cloud Sync → Removing your data**.

---

## Children's Privacy

The App is not directed at children, and the developer does not knowingly collect personal information from anyone, including children.

---

## Security

Books, audiobooks, highlights, notes, dictionaries and settings are stored on your device. When you use Cloud Sync, data is sent to Google Drive over an encrypted (HTTPS) connection and stored in the App's private folder, which only the App can access under your Google account.

---

## Changes to This Policy

This Privacy Policy may be updated periodically. Any updates will be reflected on this page with a revised "Last updated" date.

---

## Contact

Questions regarding this Privacy Policy may be directed to:

**forgeapp45@gmail.com**
