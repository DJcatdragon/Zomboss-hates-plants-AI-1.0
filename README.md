# Zomboss Hates Plants AI

A GitHub-ready installable web app (PWA) that runs a small language model on-device using WebLLM.

## What it does
- No user account, API key, subscription, or paid AI service is built in.
- Chat history is stored in this browser's local storage.
- The model runs on-device after its first download.
- The app shell can be cached for repeat visits.
- Includes a basic safety instruction for child protection and serious harm.

## Important device requirements
This is a real app project, but local AI is demanding. It needs a modern browser with WebGPU support, enough free storage, and enough memory. The first model download is large and requires internet. Some Android phones may not support WebGPU or may run out of memory. The bundled Qwen 0.5B model is intentionally small; its answers are not comparable to large cloud AI systems. This app does not promise unrestricted output or perfect safety.

## Publish it on GitHub Pages
1. Create a new public GitHub repository named `zomboss-hates-plants-ai`.
2. Upload all files and folders from this project to the repository's `main` branch (keep the `.github/workflows/deploy.yml` file).
3. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**.
4. Open the **Actions** tab and wait for “Deploy Zomboss Hates Plants AI to GitHub Pages” to finish.
5. Open the Pages URL on your Android phone in Chrome.
6. In Chrome, tap **⋮ → Add to Home screen** or **Install app**.

## Run it locally
Install Node.js 20+, then:
```bash
npm install
npm run dev
```
Open the local URL printed by Vite.

## Model and privacy
The model files are fetched from the WebLLM model distribution on first load and cached by the browser. Chat messages are processed in the browser by the downloaded model; they are not sent to an AI API by this app. The app does load its JavaScript dependency from npm during build. Browser/hosting providers may still collect their normal connection logs. Clearing browser storage may remove saved conversations and cached model data.

## Limitations
- This is an installable PWA, not a Play Store APK.
- GitHub Pages hosts the app files; it does not host or pay for AI inference.
- The AI model download can be several hundred MB.
- Android WebGPU support varies by device and browser.
- The safety prompt is not a hard security boundary; small local models can make mistakes.

## Custom artwork
The generated Zomboss-themed artwork is used as the app icon and welcome-screen image (`public/zomboss-cover.png`).
