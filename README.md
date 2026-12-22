# ConvoLab Study Tracker

I built this Chrome extension to track Japanese practice outside [ConvoLab](https://convo-lab.com/) and turn a line of dialogue into a listening exercise.

| Study time | Listening cards |
| --- | --- |
| ![The extension showing an active Satori Reader session](store-assets/screenshot-1280x800.png) | <img src="store-assets/audio-card-editor.png" alt="Trimming a sample Japanese sentence in the waveform editor" width="360"> |
| Tracks active WaniKani reviews and Satori Reader articles. | Select a subtitle, trim the audio, and preview the card. The screenshot uses example dialogue and a synthetic waveform. |

## Get started

1. Use Chrome 120 or newer and a ConvoLab account with access to the relevant study features.
2. To load a local copy, open `chrome://extensions`, enable **Developer mode**, choose **Load unpacked**, and select the `extension` directory.
3. Sign in through the popup. Open a WaniKani review or Satori Reader article for automatic tracking. For Netflix or YouTube, choose **Enable on this tab** and use **+ Card** beside a Japanese subtitle.

Video capture is opt-in for each tab. Review the trimmed audio, text, and optional image before creating a card. Read the [privacy policy](PRIVACY.md) for details.

## How tracking works

Tracking runs only while a supported study page is visible:

- a secure `wanikani.com/subjects/review` page or
  `satorireader.com/articles/<article>` page is visible;
- its tab is active and its Chrome window is focused;
- Chrome reports the user as active; and
- the page has received interaction within five minutes.

The content script sends only the current URL, page visibility, and interaction
timestamps. It never reads or transmits WaniKani answers, Satori Reader article
content, form values, or page content.

Completed sessions are submitted to `https://convo-lab.com` using retry-safe
client UUIDs. WaniKani sessions are saved as WaniKani reviews, while Satori
Reader sessions are saved separately as reading immersion. Failed uploads
remain in bounded queues separated by ConvoLab
account; permanently invalid entries are isolated so they cannot block later
sessions.
The ConvoLab access token is stored in `chrome.storage.local` with access
restricted to trusted extension contexts, so supported-site content scripts
cannot read it. Host-scoped content-script connections stop tracking after a
tab navigates elsewhere without granting access to unrelated tab URLs.

## Netflix and YouTube dialogue capture

While signed in, open a Netflix or YouTube video, click the extension, and
select **Enable on this tab**. The extension then:

- displays Japanese and English subtitle tracks together when the title makes
  those tracks available;
- keeps up to three minutes of that tab's audio in memory only;
- adds a **+ Card** control beside each current Japanese subtitle; and
- opens a waveform editor with draggable handles and keyboard-editable start/end
  times, playback, and optional 25 ms fade-in and fade-out edges;
- keeps a bounded, temporary buffer of video stills and offers up to five from
  the trimmed audio span, with **No image** selected by default; and
- optionally includes the chosen screenshot on the front of the listening card.

Screenshots are sampled about once every 1.2 seconds, cropped to the video,
and kept in memory for up to three minutes (at most 16 MiB of encoded images).
Browser protection may make screenshots unavailable, particularly on Netflix.
Blank captures are skipped; audio-only cards remain available.
Netflix subtitle metadata is read only after enabling capture. If the title was
already loaded, reopen it after enabling so the extension can see its subtitle
tracks. The editor supports Tab navigation and Escape to cancel.

Creating the card submits the edited text, trimmed WAV, and optional selected
image in one multipart request to `POST /api/study/cards/capture`. Card creation,
both media attachments, and queue-front promotion commit atomically. The editor
retains a stable card ID across retries, preventing duplicates after a lost
response while the editor remains open; unsent cards are not saved across tab
closure. Stopping capture, closing the tab, navigating to another site, or
signing out discards the buffers.

Stopping capture preserves an already open editor so a failed save can be
retried with the same card ID. Closing the editor or tab discards that draft;
signing out or changing accounts also clears it. Subtitle text and video
metadata come from the video page and should be reviewed before creating a card.
An expired session stops recording but preserves the draft for same-account
sign-in and retry. Draft authorization is tied to the capturing tab and account.

See the [privacy policy](PRIVACY.md) for the complete data-handling disclosure.

## Local development

Run `npm test` with Node.js 20 or newer from the repository root. The tests use the built-in Node test runner and need no account or live media. [GitHub Actions](.github/workflows/test.yml) runs them for pull requests and updates to main.

Development happens through pull requests. See [the review guidance](CLAUDE.md) for session boundaries, uploads, and privacy checks.
