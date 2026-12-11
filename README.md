# Quick Video Downloader — MVP

A mobile-first web app for downloading **direct video-file URLs** that you are authorized to save. It preserves the source bytes and does not re-encode the video.

## Important scope
This starter is **not** a universal social-media downloader. A URL to an Instagram, YouTube, TikTok, Facebook, or other platform page is not the same as a direct video-file URL. Platform-specific downloads require authorized integrations and must follow each platform's API, terms, copyright rules, authentication requirements, and DRM restrictions. This project deliberately does not scrape accounts or bypass access controls.

## Requirements
- Node.js 20 or newer
- npm

## Run locally
```bash
npm install
npm run dev
```
Open the Vite URL shown in the terminal (usually `http://localhost:5173`). The API runs on port `8787`.

## Production build
```bash
npm run build
npm start
```
Serve the generated `dist/` folder from a static host and run the API server behind HTTPS. Configure your reverse proxy so `/api` reaches the Node server. For a simple single-origin deployment, serve `dist/` from your preferred static host and proxy `/api/*` to port 8787.

## iPhone
Open the deployed HTTPS website in Safari. Paste a direct video-file URL, analyze it, then download. Depending on iOS/Safari behavior, use Share → Save to Files. Saving directly to Photos is not guaranteed by a normal website.

## Production hardening before public launch
- Add authentication, per-user quotas, rate limiting, request size limits, abuse monitoring, and structured logs.
- Put a strict egress proxy/firewall in front of the downloader. The sample validates public DNS results and redirects, but production SSRF defense should also pin resolved IPs during the connection to prevent DNS rebinding.
- Enforce maximum file size and download duration.
- Add concurrency limits and temporary-file cleanup if you later add transcoding or merging.
- Add only official/authorized platform adapters. Do not bypass login, paywalls, DRM, or technical restrictions.
- Add automated tests for redirects, IPv4/IPv6 private ranges, MIME types, range requests, and interrupted transfers.

## Current functionality
- Responsive dark/light interface
- Direct video URL validation and metadata probe
- Original-byte streaming download
- Range forwarding when the source supports it
- Local-only recent download history
- Basic URL/SSRF safeguards (not a substitute for production network isolation)


## One-service free deployment on Render
This repository includes `render.yaml` for a single Render Web Service. It builds the Vite frontend and serves it from Express alongside the API.

1. Push the project folder to a GitHub repository.
2. Sign in to Render and choose **New → Blueprint**.
3. Connect the GitHub repository containing `render.yaml`.
4. Review the detected service and choose the **Free** plan.
5. Apply the Blueprint and wait for the first deploy.
6. Open the `onrender.com` URL shown in the Render dashboard.

The free service can take about a minute to wake after 15 minutes idle. Large video downloads consume outbound bandwidth and the free service is not intended for production use. Do not use this free setup for heavy traffic or large-scale public downloading.
