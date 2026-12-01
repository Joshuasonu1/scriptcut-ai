# ScriptCut AI

Free, offline video studio for Windows. Edit video by editing text: transcribe locally, cut words, remove silences, export video, and export timeline XML with captions.

## Install on Windows

Requirements:
- Windows 10 or 11 (64-bit).
- Python 3.12 installed on the PC. The installer does not include Python yet.
- GPU: NVIDIA GPUs are supported and tested. They make transcription much faster. Other GPUs (AMD, Intel) and PCs without a GPU still work, but transcription runs on the CPU and is much slower. AMD and Intel GPU acceleration is not supported yet.

Step 1 - Download from the Releases page: ScriptCutAI-Setup.exe and ScriptCutAI-Payload.zip. Keep both files in the same folder.

Step 2 - Run ScriptCutAI-Setup.exe. Windows may show "Windows protected your PC" because the installer is not code-signed. Click More info, then Run anyway.

Step 3 - Follow the setup wizard. It installs to your user folder and creates a desktop shortcut called ScriptCut AI.

Step 4 - Open ScriptCut AI from the desktop shortcut. It starts a local server on your PC and opens the editor in its own window.

## First run

Create a local account when the app asks for one. Accounts and projects are stored only on your PC.

To transcribe, choose a language and a Whisper model, then click Transcribe. The first transcription downloads the model once, which can take several minutes. Larger models give better results and need more memory.

## Export

- Export video: Export button, then Start Local FFmpeg Render (MP4, with captions burned in).
- Export XML + Captions (ZIP): for Premiere Pro or DaVinci Resolve. The ZIP has the timeline XML and captions as SRT.

## Privacy

Everything runs on your computer. Videos, transcripts and projects never leave your PC, and no internet connection is needed after the model is downloaded.

## Troubleshooting

- Transcription fails with a memory error: close other heavy apps such as browsers or video editors, then try again.
- Transcription is very slow: check that the NVIDIA GPU driver is installed. Long videos are much faster on a GPU.
- The app does not open: check that Python 3.12 is installed, then run ScriptCutAI.exe from the install folder and check the console for errors.
