<p align="center"><img src="assets/logo.png" width="96" alt=""></p>

<h1 align="center">Dhito</h1>

<p align="center"><b>Find any file on your Mac by describing it.</b><br>
Searches inside your documents, photos, videos, recordings and notes. Your files never leave your Mac.</p>

<p align="center"><a href="https://github.com/manzitwaal/ml-release/releases/latest/download/dhito-production.dmg"><b>Download for Mac</b></a> ·
<a href="https://dhito.io"><b>Website</b></a> ·
<a href="https://dhito.io/user-guide/"><b>User guide</b></a> ·
<a href="https://dhito.io/changelog/"><b>Changelog</b></a><br>
<sub>Free for 14 days. No account, no card. Apple Silicon, macOS 13 or later.</sub></p>

<p align="center">
<a href="https://github.com/manzitwaal/ml-release/releases/latest"><img src="https://img.shields.io/github/v/release/manzitwaal/ml-release?style=flat-square&label=version" alt="Latest version"></a>
<img src="https://img.shields.io/badge/macOS-13%2B-lightgrey?style=flat-square" alt="macOS 13 or later">
<img src="https://img.shields.io/badge/Apple%20Silicon-required-lightgrey?style=flat-square" alt="Apple Silicon required">
</p>

<p align="center"><img src="assets/demo.gif" width="800" alt="Dhito finding a photographed receipt from a description, opening a messaging app by its purpose, finding a contract by its deadline, and answering a question about that contract."></p>

You remember what was in the file, not what it was called. Dhito reads the folders you choose, right on your Mac, and
lets you search them in plain words. When you've found the file, you can convert it, compress it, rename it or ask it
a question without leaving the window.

## What you can find

- "receipt from the blue coffee shop" finds the photo, even if it's called `IMG_4127.jpg`
- "contract with the October deadline" finds the PDF
- "when did we talk about the pricing change" finds the recording, and the moment in it
- "sunset by the lake" finds the picture, and text inside screenshots is searchable too
- "messaging app" finds Messages, WhatsApp and Telegram, so you can open an app by what it's for

<p align="center"><img src="assets/recording.png" width="700" alt="A search for 'when did we talk about the pricing change' with a planning call video as the best match."></p>

## What you can do next

- **Run a file tool.** About 50 of them: convert images, documents, audio and video, compress to a size, merge and
  split PDFs, remove location data from photos, trim recordings, and more. Tools write a new file and never overwrite
  the original.
- **Chat with a file.** Ask a question about one file and get an answer drawn from it, with citations.
- **Rename with AI.** Turn `IMG_4421.pdf` into `Tax_Return_2023.pdf`, one file at a time or in a batch.
- **Get a quick answer.** Type a sum, a unit or currency conversion, a time zone, a color or a word to define, and the
  answer appears above your results.

<p align="center"><img src="assets/tools-menu.png" width="700" alt="The menu on a PDF result, with tools such as Split, Compress, Watermark and Extract text."></p>

## Private

Your files are read, indexed and searched on your Mac. They are never uploaded, and there is no cloud AI behind search
or chat. Once its models have downloaded, Dhito can search without an internet connection.

Dhito does go online for a few things: checking your license, checking for updates, downloading its AI models,
fetching daily exchange rates for currency answers, and sending an error report after a crash. Error reports don't
include your files, file paths or searches. If you mark results as unhelpful, the feedback you send includes your search unless you untick
**Include query**. The [privacy policy](https://dhito.io/privacy/) has more.

## Install

1. [Download the DMG](https://github.com/manzitwaal/ml-release/releases/latest/download/dhito-production.dmg), open it,
   and drag Dhito to Applications. It's signed and notarized by Apple.
2. Open Dhito and pick a few folders. Documents and Downloads are a good start.
3. Press **⌥ Space** in any app and describe what you're looking for.

Or install it with [Homebrew](https://brew.sh), then carry on from step 2:

```sh
brew tap dhito-app/tap
brew trust --cask dhito-app/tap/dhito
brew install --cask dhito
```

On Homebrew versions before 6.0, skip the `brew trust` line.

You can search while the first pass is still running. A large library, especially one with a lot of video, can take
hours to finish. Dhito keeps itself up to date after that.

**You'll need** a Mac with Apple Silicon (M1 or later), macOS 13 or later, and 8 GB of memory (16 GB recommended).
Intel Macs aren't supported.

By downloading Dhito you agree to the [terms](https://dhito.io/terms/).

## Shortcuts

| Keys | What it does |
|---|---|
| ⌥ Space | Shows or hides Dhito from any app (you can change it) |
| ↑ ↓ | Moves through the results |
| Return | Opens the file or app |
| ⌘K | Opens the actions menu |
| ⌘T | Opens the file tools |
| ⌘⇧C | Picks any file to chat with |
| ⌘C | Copies a quick answer |
| ⌘Z | Undoes the last tool run |

## What it reads

Only the folders you choose, and only the kinds of file you leave switched on:

- **Documents:** PDF, Word, PowerPoint, OpenDocument, RTF, EPUB, Markdown and plain text
- **Spreadsheets:** Excel, OpenDocument and CSV
- **Images:** JPEG, PNG, HEIC, WebP, PSD, TIFF and camera RAW
- **Audio and video:** MP3, M4A, WAV, FLAC, MP4, MOV, MKV and more
- **Code and config:** the common languages and formats
- **Notes, if you turn them on:** Apple Notes, Obsidian vaults and other Markdown folders

Pages, Keynote and Numbers files aren't supported. Here is the
[full list of file types](https://dhito.io/dhito-facts/#extensions).

## Pricing

Every feature is free for 14 days. After that, it's **$4.99 a month**, or **$99 once** for one Mac with all future
updates included. [See pricing](https://dhito.io/pricing/).

## FAQ

**How is this different from Spotlight?** Spotlight is great when you know the name or an exact word. Dhito is for when
you only remember what the file was about, what was in the picture, or what somebody said. They work fine side by side.

**Which languages can I search in?** You choose when you first open Dhito. English only is smaller and faster.
Multilingual understands searches in over 100 languages and uses about 700 MB more memory.

**Will it slow down my Mac?** The first pass is the heavy part, and it runs in the background. After that, Dhito only
has new and changed files to read.

**Can I chat with all my files at once?** No. Chat works with one file at a time.

**Is there a Windows version?** Not yet. You can [join the waitlist](https://dhito.io/windows/).

**Is Dhito open source?** No. This repository is where we publish Dhito's downloads and updates; it doesn't contain the
source code.

**How do I remove it?** Quit Dhito and move it from Applications to the Trash. To remove the search index too, delete
`~/Library/Application Support/com.dhito.app`. If you moved the index to another drive, delete it there as well. Your
own files aren't affected. With Homebrew, `brew uninstall --zap --cask dhito` removes the app and its data, except an index
you moved to another drive.

## Help

Email [contact@dhito.io](mailto:contact@dhito.io) with questions or bug reports, or start with the
[user guide](https://dhito.io/user-guide/).

<sub>© Dhito. All rights reserved. Mac, Spotlight and Apple Notes are trademarks of Apple Inc. Dhito isn't affiliated
with Apple.</sub>
