# Shorts Uploader

A personal Python tool that produces original short story videos and sends them to **my own** TikTok account as **drafts**. I review every draft in the TikTok app and decide whether to publish it. Nothing goes public automatically.

🌐 Website: https://arslanbekcanov20-hash.github.io/shorts-uploader/
📄 [Terms of Service](https://arslanbekcanov20-hash.github.io/shorts-uploader/terms.html) · 🔒 [Privacy Policy](https://arslanbekcanov20-hash.github.io/shorts-uploader/privacy.html)

---

## How it works

```
 topic idea ─▶ original script ─▶ voice-over ─▶ pictures + animation ─▶ music & sound ─▶ MP4
                                                                                         │
                     TikTok app (I review, edit and post)  ◀── draft in my inbox  ◀─────┘
```

1. **Story writing.** An AI language model writes an original short story script and splits it into shots.
2. **Voice-over.** Text-to-speech narrates the script; subtitles are aligned to the voice with Whisper.
3. **Visuals.** Each shot gets an AI-generated illustration, animated locally with depth-based parallax (Depth Anything V2), camera moves and light effects (rain, snow, fog, embers and so on).
4. **Sound.** Royalty-free background music and sound effects are mixed under the voice with loudness normalization and ducking.
5. **Delivery.** The finished vertical video is uploaded to TikTok with the official **Content Posting API, Upload (inbox) flow**. It arrives as a draft notification in my TikTok app, where I add the caption, check it and post it myself.

## TikTok integration

| | |
|---|---|
| **Who uses it** | Only me, with my own TikTok account. It is not a public service and has no other users. |
| **Login** | Official TikTok Login Kit (OAuth 2.0 with PKCE). Access can be revoked any time in TikTok settings. |
| **Scopes** | `user.info.basic` (show which account is connected), `video.upload` (send drafts to my inbox) |
| **Endpoint** | `POST /v2/post/publish/inbox/video/init/`, chunked upload, then `/v2/post/publish/status/fetch/` to confirm the draft was delivered |
| **Publishing** | Always done by me inside the TikTok app. The tool never publishes on its own. |
| **AI disclosure** | All videos are AI-assisted and are labeled as AI-generated content when posted. |
| **Content** | Original stories only. No re-uploads of other creators' videos, no copyrighted music. |
| **Data** | The access token stays on my own computer. No analytics, no data sharing, no data about other people. |

## Reliability

Built to run unattended on one home PC:

* resumable chunked uploads with retry and duplicate-upload protection
* network watchdog that recovers from dropped connections
* fallback between several AI providers when one is unavailable
* checkpoints, so an interrupted video continues where it stopped

## Tech stack

Python 3.11 · FFmpeg · OpenCV · NumPy · Pillow · PyTorch / Transformers (Depth Anything V2) · Whisper · HTTPX · Rich

## Contact

Questions about this app: open an issue in this repository.
