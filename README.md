# Broraa Text Extractor

Save the original text of webpages and novel chapters with meaningful Unicode filenames. This is the public release repository for the Chrome extension.

**[Download version 1.1.2](https://github.com/kakdev10k/broraa-text-extractor-releases/releases/download/v1.1.2/Broraa-Text-Extractor-1.1.2.zip)** · **[Latest release](https://github.com/kakdev10k/broraa-text-extractor-releases/releases/latest)**

## Install in Google Chrome

1. Download **Broraa-Text-Extractor-1.1.2.zip** from [Releases](https://github.com/kakdev10k/broraa-text-extractor-releases/releases/latest).
2. Extract the ZIP into a permanent folder.
3. Open `chrome://extensions` and enable **Developer mode**.
4. Click **Load unpacked** and select the extracted folder containing `manifest.json`.
5. Pin **Broraa Text Extractor** from Chrome's Extensions menu.

This is an unsigned unpacked extension, not a Chrome Web Store installation. Use Google Chrome 116 or newer on Windows 10 or Windows 11; a current Chrome version is recommended.

## Features

- Single-page preview, Copy Text, Download TXT and Quick Download.
- Clean Content and Full Page Text modes; a dedicated yue-dux chapter adapter and general article extraction.
- Chinese, Khmer, English and other Unicode text and filenames, with paragraph preservation.
- Batch URL lists and TXT import, duplicate removal, controlled inactive tabs, pause/resume/stop and retries.
- Individual UTF-8 TXT files, ZIP archives and combined TXT in original input order.
- Smart filename formats, prefix/suffix, duplicate protection, history and saved queue recovery.
- Dark/light themes and optional website permissions requested when needed.
- Direct Settings gear and compact popup with visible download controls.
- Chinese chapter-number conversion: 第二百二十三章 becomes 223.txt in Chapter Number Only mode.
- Adaptive pacing, Retry-After support, shared server cooldowns and periodic batch rests.

## Privacy and permissions

Extraction, text storage, filenames and ZIP assembly run locally. There is no account, cloud backend, paid API, AI processing or analytics. Normal webpage loading still contacts that website and runs its scripts. Website access is requested only when extraction needs it. Download permission is used to save files and track completion. The packaged README explains each permission and includes the full user guide.

## Use and update

Click the toolbar icon to extract the current HTTP/HTTPS page. Open **Batch Downloader** to paste URLs and select TXT, ZIP or combined output. **Keep the dashboard open while batch processing.** Saved text and unfinished jobs can be recovered after an interruption.

To update without losing your saved queue, copy the new release files into the **same installed extension folder**, then click **Reload** on its card at `chrome://extensions`. Do not remove/reinstall the extension. The Settings gear in the popup opens all options directly.

If files receive UUID names, temporarily disable other download-manager or text-extractor extensions, reload Broraa and retry from stored text. Chrome can let competing extensions override filenames. Chrome's download prompts and security policies remain in effect. The extension does not bypass CAPTCHAs, paywalls or access restrictions.

## Verify the download

The release includes `SHA256SUMS.txt`. In PowerShell, run:

```powershell
Get-FileHash .\Broraa-Text-Extractor-1.1.2.zip -Algorithm SHA256
```

Compare the result to the checksum file. The ZIP includes the complete loadable extension, original icons, local dependencies, licenses, README, changelog and QA documentation.

## Support

Report problems through [Issues](https://github.com/kakdev10k/broraa-text-extractor-releases/issues). Include the extension version, Chrome version and steps to reproduce. Avoid sharing private page content or credentials.

## Third-party software

Mozilla Readability 0.6.0 is licensed under Apache 2.0. JSZip 3.10.1 is used under its MIT license. Full notices are included in the ZIP's `vendor` folder and this repository's `licenses` folder.
