Last updated: 21 December 2026

# Gist privacy policy

## Who we are

Gist is an Android app by an individual developer. There is no company behind it. The developer runs no server that receives your data.

## What Gist never collects

Gist has no user accounts, analytics or ads. It does not collect your location, contacts or advertising identifiers.

## What Gist stores on your device

Gist keeps your library and settings in private app storage. This includes video details, transcripts, summaries, folders, read and sync status, and settings such as your chosen AI model and server addresses.

Gist also stores diagnostic events and local crash information. The sideloaded version keeps downloaded updates in its cache.

## API keys and backups

Gist stores your API keys and sync token only on your device, encrypted using the Android Keystore. It sends each credential to the corresponding service to authorize requests. Gist excludes these credentials from backups and device transfers. After a restore, you need to enter your keys again.

Android can back up your library and settings, including transcripts, summaries and your sync server address. On Android 12 and newer, Gist allows cloud backups only with end-to-end encryption. On Android 8 through 11, backups follow Android's rules. Gist does not require end-to-end encryption on those versions. Android skips the local diagnostic files.

## What Gist sends and why

- **YouTube** receives the video ID and standard request headers to load video details, the watch page and captions. If you add a playlist or channel and have set a YouTube API key, Gist sends the ID and key to the YouTube Data API to list the videos.
- **Google Gemini** receives your Gemini key, the transcript and instructions when you choose it for text summaries. In video modes, Gist sends the public YouTube URL so Google can fetch the video to summarize or transcribe it.
- **Anthropic** receives your Anthropic key, the transcript and instructions when you choose Claude to summarize a video.
- **An OpenAI-compatible server you choose** receives the transcript, instructions and any key you provide when you use it for summaries.

To list available Gemini or Claude models, Gist sends only the relevant API key.

**Ask** sends your question and selected titles and summaries to the AI provider. **Brief** sends selected titles and summaries to create a digest. When you ask about one video, Gist sends your question, all or part of the saved transcript or summary, and up to four previous questions and answers. These features can fall back to Gemini. Offline demo answers stay on your device.

## Desktop sync and diagnostics

If you enable sync, Gist sends your device token and library data to your own desktop sync server to keep your devices in sync. This includes video details, transcripts, summaries, folders, provider and model names, prompt versions, read status, timestamps and deletion marks.

To help diagnose processing failures, Gist sends reports to that server when you enable diagnostics with sync configured or send a report manually. Reports include app and Android versions, device model, video and attempt IDs, timestamps, processing stages, outcomes, error types, retry counts and HTTP status codes. They exclude error messages, transcripts, summaries and API keys.

Gist uses HTTPS for YouTube, Gemini, Anthropic and GitHub. Connections to your desktop server or an OpenAI-compatible server can be unencrypted if you use HTTP on your device or local network.

## Update checks

Only the sideloaded version checks GitHub for updates when you open Gist and daily. It requests the latest release without account data and downloads the APK if you choose to install an update.

## Sharing, exports and speech

- **Share** sends the summary to the app you choose. **Copy** puts it on the clipboard.
- When you report a summary, Gist passes the video ID and your reason to an email app or another app you choose. It does not attach the summary, transcript or keys.
- Gist shares a local crash report only when you tap **Share**. It contains exception names and stack frames without error messages.
- An export sends a Markdown file to the storage provider you choose, which may upload it to the cloud. It includes summaries, video titles, channels, links, folder details and any full transcripts you request.
- To read summaries aloud, Gist uses your device's speech engine. That engine may use the internet.

## Retention and deletion

Summaries stay on your device until you delete them in Gist or uninstall the app. When you delete a summary, Gist marks it as deleted so the change can sync. Uninstalling Gist removes its local app data.

Gist cannot delete copies held by third parties. Each recipient's own policies govern how long it keeps data and how you can delete it. See the privacy policies for [Google](https://policies.google.com/privacy), [Anthropic](https://www.anthropic.com/legal/privacy) and [YouTube](https://www.youtube.com/t/privacy).

## Children

Gist is not directed at children under 13.

## Changes to this policy

We publish changes on this page and update the date at the top.

## Contact

For privacy questions, [open an issue on GitHub](https://github.com/ErmisCho/gist-releases/issues).
