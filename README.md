```markdown
# Teams Meeting Capture Tool

A browser-based screen capture and video recording tool with integrated voice/audio track extraction capabilities. Designed for capturing Microsoft Teams meetings (or any screen content) without requiring browser extensions, desktop applications, or server-side processing.

---

## Overview

This tool runs entirely in the browser using modern Web APIs. It provides screenshot capture, video recording with audio, and a dedicated module for extracting voice/audio tracks from recorded or uploaded video files. All processing happens client-side — no data is ever sent to a server.

---

## Features

### Screen Capture

- **Screenshot Capture**: Instantly capture a PNG screenshot of any screen, application window, or browser tab.
- **Video Recording**: Record screen activity as WebM video with configurable codec and bitrate settings.
- **Live Preview**: Real-time preview of the captured screen source during recording.

### Audio Options During Recording

- **System Audio Capture**: Record the audio output from the shared screen or application (requires browser support and user permission).
- **Microphone Input**: Optionally mix in local microphone audio alongside system audio for narration or commentary.
- **Combined Audio Stream**: When both sources are enabled, they are mixed using the Web Audio API into a single synchronized track.

### Recording Controls

- **Pause / Resume**: Pause the recording without stopping the session, then resume seamlessly.
- **Timer Display**: Live elapsed-time counter (excluding paused intervals) displayed in HH:MM:SS format.
- **Auto-Stop**: Recording automatically stops if the user ends the screen share via the browser's native controls.

### Audio Extraction Module

- **Extract from Session Recordings**: Select any video recorded during the current session and extract its audio track.
- **Extract from Uploaded Files**: Drag-and-drop or browse for an external video file (WebM, MP4, OGG, MKV) to extract audio from.
- **Output Formats**:
  - WAV (uncompressed 16-bit PCM) — maximum compatibility, ideal for transcription or editing.
  - WebM Audio (Opus codec) — smaller file size, suitable for sharing or streaming.
- **Configurable Sample Rates**: 48 kHz (standard), 44.1 kHz (CD quality), 22.05 kHz (low), or 16 kHz (speech-optimized for voice recognition pipelines).
- **Waveform Visualization**: Visual representation of the extracted audio signal rendered on a canvas element.
- **In-Browser Playback**: Preview extracted audio immediately without downloading.
- **Extraction History**: All extracted audio files are listed with metadata (channels, sample rate, duration, file size) and can be individually played, downloaded, or deleted.
- **Quick Extract**: A dedicated button on each video capture card allows one-click extraction without navigating to the extraction panel.
- **Fallback Extraction Method**: If direct `decodeAudioData()` fails for a given container format, the tool automatically falls back to a `MediaElementSource`-based extraction pipeline.

### Captures Management

- **Captures Gallery**: Grid view of all screenshots and recordings with thumbnails.
- **Individual Download**: Download any single capture to disk.
- **Bulk Download**: Download all captures at once.
- **Delete / Clear**: Remove individual items or clear the entire session.

---

## System Requirements

### Supported Browsers

| Browser         | Screen Capture | System Audio | Mic Input | Audio Extraction |
|-----------------|:--------------:|:------------:|:---------:|:----------------:|
| Google Chrome   | ✅             | ✅           | ✅        | ✅               |
| Microsoft Edge  | ✅             | ✅           | ✅        | ✅               |
| Mozilla Firefox | ✅             | ⚠️ Limited   | ✅        | ✅               |
| Safari          | ⚠️ Partial     | ❌           | ✅        | ⚠️ Partial       |

> **Note**: System audio capture requires selecting a browser tab (not a window or entire screen) in some browsers. Firefox has limited support for system audio in `getDisplayMedia`. Safari does not support `getDisplayMedia` system audio and has inconsistent `AudioContext.decodeAudioData` behavior with certain codecs.

### Minimum Requirements

- A modern browser with support for the following Web APIs:
  - `navigator.mediaDevices.getDisplayMedia()`
  - `MediaRecorder`
  - `AudioContext` / `OfflineAudioContext`
  - `Canvas 2D`
- HTTPS or `localhost` (screen capture APIs require a secure context)
- No server, database, or backend required

---

## Installation & Usage

### Running Locally

Since this is a self-contained HTML file, no build tools or package managers are needed.

1. Save the HTML file (e.g., `capture-tool.html`) to your local machine.
2. Open it in a supported browser:
   - Double-click the file to open it directly (some browsers may restrict `getDisplayMedia` on `file://` URLs).
   - **Recommended**: Serve it over a local HTTPS or HTTP server.

#### Using Python's built-in server:

```bash
# Python 3
python -m http.server 8080

# Then open http://localhost:8080/capture-tool.html
```

#### Using Node.js (with `npx`):

```bash
npx serve .
# Then open the URL printed in the terminal
```

### Deploying to a Web Server

Upload the HTML file to any static hosting service:

- GitHub Pages
- Netlify
- Vercel
- AWS S3 + CloudFront
- Any web server (Apache, Nginx, etc.)

The only requirement is that the page is served over **HTTPS** (screen capture APIs will not work on insecure origins, except `localhost`).

---

## Usage Guide

### Taking a Screenshot

1. Click **"Capture Screenshot"**.
2. A browser prompt will ask you to select a screen, window, or tab.
3. Select your Teams meeting window or tab.
4. The screenshot appears in the Captures gallery and can be downloaded as a PNG.

### Recording a Video

1. Configure your desired settings:
   - **Format**: WebM with VP9+Opus (recommended), VP8+Opus, or default WebM.
   - **Quality**: High (8 Mbps), Medium (4 Mbps), or Low (2 Mbps).
   - **Audio**: Check "Capture system audio" and/or "Include microphone".
2. Click **"Start Recording"**.
3. Select the screen/window/tab to capture (choose a browser tab for best audio capture).
4. The live preview and timer will activate.
5. Use **Pause** to temporarily halt recording if needed.
6. Click **"Stop"** to end the recording.
7. The video appears in the Captures gallery and can be downloaded as a WebM file.

### Extracting Audio from a Recording

#### From a Session Recording:

1. Scroll to the **"Voice / Audio Track Extraction"** section.
2. Ensure the **"From Session Recordings"** tab is active.
3. Select a recording from the dropdown menu.
4. Choose your output format (WAV or WebM Audio) and sample rate.
5. Click **"Extract Audio Track"**.
6. Wait for processing to complete — a progress bar and status messages indicate progress.
7. Preview the extracted audio in the built-in player and view the waveform.
8. Click **"Download Audio"** to save the file.

#### From an Uploaded Video File:

1. Switch to the **"Upload Video File"** tab.
2. Drag and drop a video file onto the drop zone, or click to browse.
3. Configure output format and sample rate.
4. Click **"Extract Audio Track"**.
5. The extraction uses the same pipeline and outputs are available for preview and download.

#### Quick Extract from Captures Gallery:

- Each video in the captures gallery has a 🎵 button that triggers immediate audio extraction (WAV, 48 kHz) without needing to scroll to the extraction panel.

---

## Technical Architecture

### Audio Extraction Pipeline

```
┌─────────────────┐
│  Source Video    │  (Blob from recording or File from upload)
│  (WebM/MP4/OGG) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ArrayBuffer     │  (.arrayBuffer())
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────┐
│  AudioContext.decodeAudioData() │  Primary method
└────────┬───────────────────┬────┘
         │                   │
    ✅ Success          ❌ Failure
         │                   │
         ▼                   ▼
┌─────────────┐    ┌──────────────────────┐
│ AudioBuffer │    │ Fallback: Video      │
│             │    │ Element + MediaSource │
└──────┬──────┘    │ + MediaRecorder      │
       │           └──────────┬───────────┘
       │                      │
       ▼                      ▼
┌─────────────────────────────────┐
│         AudioBuffer             │
│  (PCM float32 channel data)     │
└────────┬───────────────┬────────┘
         │               │
    WAV Output      WebM Output
         │               │
         ▼               ▼
┌─────────────┐  ┌────────────────────┐
│ Manual RIFF │  │ MediaRecorder +    │
│ WAV Encoder │  │ BufferSource Node  │
│ (16-bit PCM)│  │ → WebM Opus       │
└──────┬──────┘  └─────────┬──────────┘
       │                    │
       ▼                    ▼
┌─────────────────────────────────┐
│        Output Blob              │
│  (Available for preview/download)│
└─────────────────────────────────┘
```

### WAV Encoding Details

The WAV encoder writes a standard RIFF/WAVE file with:

- Format: PCM (format code 1)
- Bit depth: 16-bit signed integer
- Channel interleaving for stereo/multi-channel sources
- Proper byte-rate and block-alignment headers
- Float32 to Int16 conversion with clamping

### Key Web APIs Used

| API | Purpose |
|-----|---------|
| `getDisplayMedia()` | Screen/window/tab capture |
| `getUserMedia()` | Microphone access |
| `MediaRecorder` | Video/audio encoding to WebM |
| `AudioContext` | Audio decoding, mixing, routing |
| `decodeAudioData()` | Extracting audio from video containers |
| `createMediaStreamDestination()` | Routing audio for recording |
| `Canvas 2D` | Screenshot rendering, waveform visualization |
| `Blob / URL.createObjectURL()` | In-memory file handling |

---

## File Outputs

| Output Type | Format | Extension | Typical Size |
|-------------|--------|-----------|--------------|
| Screenshot | PNG | `.png` | 500 KB – 5 MB |
| Video Recording | WebM (VP9/VP8 + Opus) | `.webm` | 5 – 50 MB/min |
| Extracted Audio (WAV) | RIFF PCM 16-bit | `.wav` | ~10 MB/min (stereo 48kHz) |
| Extracted Audio (WebM) | WebM Opus | `.webm` | ~0.5 – 1 MB/min |

---

## Limitations

1. **System Audio**: Capturing system/tab audio is only reliably supported in Chromium-based browsers and typically only when sharing a browser tab (not a window or entire screen).

2. **Format Support**: The tool outputs WebM format for video. MP4 output is not available due to browser `MediaRecorder` limitations (no native H.264 muxing in most browsers).

3. **Large Files**: Very long recordings may consume significant memory since all data is held in browser memory. For recordings exceeding 1–2 hours, consider using a desktop application.

4. **Audio Extraction Fallback**: The fallback extraction method (via a `<video>` element) plays the video in real-time to capture audio. This means extraction time equals video duration for files that cannot be directly decoded.

5. **Codec Compatibility**: Some video containers/codecs (especially certain MP4 variants with AAC audio) may not be decodable by `AudioContext.decodeAudioData()` in all browsers. The fallback method handles most of these cases.

6. **No Persistence**: All captures and extracted audio are stored in browser memory only. Refreshing or closing the page will lose all data. Always download important files before leaving.

---

## Privacy & Security

- **No server communication**: All processing is done entirely in the browser. No data is uploaded, transmitted, or stored externally.
- **No cookies or storage**: The tool does not use `localStorage`, `sessionStorage`, cookies, or any persistent storage mechanism.
- **Secure context required**: The tool must be served over HTTPS (or localhost) to access screen capture APIs.
- **User consent**: All captures require explicit user permission via browser-native permission prompts.

---

## Browser Permissions Required

| Permission | When Requested | Required For |
|------------|----------------|--------------|
| Screen Capture | On first capture action | Screenshots and video recording |
| Microphone | When "Include microphone" is checked | Recording mic audio alongside screen |
| Audio Playback | Automatic (no prompt) | Previewing extracted audio |

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Screen sharing was cancelled" | Ensure you select a source in the browser prompt. Don't click Cancel. |
| No audio in recording | Make sure "Capture system audio" is checked and you selected a **browser tab** (not window/screen). |
| Audio extraction fails | Try a different sample rate. If the file is MP4, the fallback method should engage automatically. |
| Waveform is flat/silent | The source video may not contain an audio track, or the audio track is silent. |
| Page is slow after long recording | Large recordings consume RAM. Download and delete old captures to free memory. |
| Tool doesn't load/work | Ensure you're using HTTPS or localhost, and a supported browser (Chrome/Edge recommended). |

---

## License

This tool is provided as-is for personal and educational use. No warranty is expressed or implied. You are responsible for complying with applicable laws regarding recording meetings (including obtaining consent from all participants where required).

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | Initial | Screenshot capture, video recording with audio |
| 2.0 | Current | Added audio/voice track extraction module, waveform visualization, extraction history, file upload support, dual output formats, fallback extraction method |
```

This README covers all aspects of the tool including features, setup, usage instructions, technical architecture, limitations, and troubleshooting. It's written in standard Markdown and can be placed alongside the HTML file in a repository.