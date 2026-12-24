![Django Download Studio for Windows](assets/banner.svg)

<div align="center">

**Download video and audio, trim clips and manage your queue on Windows.**

[![Download for Windows](https://img.shields.io/badge/Download_for_Windows-DjangoSetup.exe-ffda39?style=for-the-badge&labelColor=242128)](https://github.com/Alexise21/Django-Downloader/releases/latest/download/DjangoSetup.exe)
[![Latest release](https://img.shields.io/github/v/release/Alexise21/Django-Downloader?style=for-the-badge&color=b9a5ff&labelColor=242128&label=Latest)](https://github.com/Alexise21/Django-Downloader/releases/latest)

[Installation](#installation) · [Browser extension](#browser-extension) · [Updates](#updates) · [Troubleshooting](#troubleshooting)

</div>

## Installation

1. [Download DjangoSetup.exe](https://github.com/Alexise21/Django-Downloader/releases/latest/download/DjangoSetup.exe) and run it on Windows. **Choose the EXE** on the release page. GitHub’s automatic source archives contain this documentation.
2. Stay connected to the internet during first setup. The installer prepares a Python environment and checks for FFmpeg and Deno. Allow several minutes for the first installation.
3. Launch **Django** from the Start menu or desktop. The browser extension is optional.

### Your first download

Select **Add URL**, paste the video’s page link and click **Analyze formats**. Choose an output, check **Save / advanced** for the destination, then select **Add download**.

| What you need | What to choose |
| --- | --- |
| A clip for an edit | **Recommended for Editing** uses H.264 video and AAC audio with source colour preserved. |
| The highest available source quality | Choose **Maximum Source Quality** and check the resolution, frame rate and codec. |
| Only the audio | Open **Audio** and choose a format such as WAV, MP3 or FLAC. |
| Part of a longer recording | Enable **Timestamp clip** under **Trim clip**. Enter Start and End, then choose **Accurate** or **Fast keyframe**. |
| A different project folder each time | Enable **Options → Ask for a folder for each new download**. |

**Example** — To save 15 seconds of an interview, enter `00:02:10.000` for Start and `00:02:25.000` for End. Accurate mode re-encodes for precise cuts. Fast keyframe mode can start at a nearby keyframe.

## Browser extension

Send a video from Chrome or Edge with **right-click → Download with Django**. The helper can launch the desktop app when it’s closed.

1. In Django, choose **Help → Browser extension folder**. Keep that folder open.
2. Open `edge://extensions` or `chrome://extensions` in your browser.
3. Enable **Developer mode**, click **Load unpacked** and select the folder containing `manifest.json`.
4. Refresh any open video tabs. Right-click a video or use the toolbar icon on a video page. Confirm **Open Django** if your browser asks.

### Sites and signed-in access

| Source | Best link to use |
| --- | --- |
| YouTube | A watch page, Short or shared video link |
| X / Twitter | The individual post containing the video |
| Instagram | A Reel or video post |
| Amar Ujala | The video article page, including supported first-party embeds |
| Other websites | A supported page or direct media link, such as MP4 or HLS |

Django uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) for extraction. A website may change its player or restrict a specific video. Available formats vary by link and account.

**Signed-in access is optional.** In the browser’s **Extensions → Django Browser Helper → Details → Extension options**, enable only the sites you trust. Sign in on the original website, then send the link again.

For enabled sites, the helper sends site cookies to the desktop app on this computer when you send a link. Django tries public access first and can retry with the supplied session. Your account must meet the site’s age, membership and access requirements. Use the app for media you have permission to download.

### Find media in a tab

Pin Django, choose **Enable detection**, review the requested website access and refresh your tab. Play the media and open the extension to filter by audio, video or stream. Choose **Save file** for a direct file or **Django** to open it in the app. Supported players also show a floating download button.

Detection is optional. You can still right-click or choose **Send page to Django** with detection off. Temporary links can expire or contain private access information. Keep them private.

## Updates

Django checks GitHub Releases shortly after startup and every 24 hours while open. For a manual check, use **Help → Check for updates**.

**Upgrading from 2.4.x?** Close Django and run [DjangoSetup.exe](https://github.com/Alexise21/Django-Downloader/releases/latest/download/DjangoSetup.exe) once. Version 2.5.1 fixes the incorrect installer warning in 2.5.0.

For future releases, click **Update available** on the toolbar. Leave Django open and close any dialogs. Django verifies the installer, waits for active downloads to finish, installs changed files and restarts. Settings and the queue stay in your Windows profile.

After a browser helper update, click **Reload** on its extension card and refresh open video tabs. If you loaded an older portable copy, point the browser to the folder shown in Django’s Help menu.

[Latest release and installer](https://github.com/Alexise21/Django-Downloader/releases/latest) · [All releases](https://github.com/Alexise21/Django-Downloader/releases)

## Troubleshooting

<details>
<summary><strong>The browser opens a helper tab but Django stays closed</strong></summary>

Click **Open Django** and accept the browser prompt. If the app is already open, click **Retry connection**. Verify that only one Django helper is enabled and that it points to the installed extension folder.

</details>

<details>
<summary><strong>A video fails to analyse or returns a 404</strong></summary>

Open the original post, copy its page URL and run **Analyze formats** again. For a failed job, choose **Choose another format** or right-click the job and select **Re-analyze with new settings**. If the site requires an account, check your session preference above.

</details>

<details>
<summary><strong>Conversion fails or a player cannot open a clip</strong></summary>

Check the FFmpeg path in **Options**. If the error mentions unknown colour primaries, keep the source colour space and re-analyse. For editing compatibility, try **Recommended for Editing**.

</details>

<details>
<summary><strong>How do I report a bug?</strong></summary>

[Open an issue](https://github.com/Alexise21/Django-Downloader/issues/new) with your Django version, Windows version, browser, the steps that triggered the issue and the error from **Show Details**. Include a public example link when possible. Remove cookies, account information, private URLs and personal file paths before posting.

</details>

---

Built with [Python](https://www.python.org/), [Qt for Python](https://doc.qt.io/qtforpython-6/), [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [FFmpeg](https://ffmpeg.org/). Maintained by [Alexise21](https://github.com/Alexise21).
