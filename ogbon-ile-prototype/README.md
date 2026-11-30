# Ọ̀gbọ́n Ilẹ̀ — Deployable MVP prototype

A dependency-free static web prototype. It runs entirely in the browser.

## Run locally
Open `index.html` in a modern browser, or serve this folder with any static file server.

## Deploy
- **Netlify:** drag the unzipped `ogbon-ile-prototype` folder into Netlify Drop.
- **Vercel:** import the folder/repository as a static site; no build command is needed and the output directory is the project root.
- **GitHub Pages:** upload `index.html` to a repository and enable Pages.

## Included
- Farmer and extension-worker views
- Local demo profile
- AgroVoice sample-response assistant
- Crop issue form with image preview
- Expert case queue and guidance entry
- Local browser storage so demo data persists on the same browser/device

## Important limitations
This is a functional **front-end demo**, not a production agricultural AI service:
- AgroVoice uses illustrative, rule-based sample responses; it is not connected to a live AI model.
- Crop photo upload previews the image but does not diagnose it.
- Cases and profiles are stored in the browser's local storage, not shared across devices or users.
- No authentication, cloud database, backend, WhatsApp/SMS, or production security is included.
- Expert and farmer views share data only when used in the same browser on the same device.

Do not present simulated guidance or image upload as live AI diagnosis. For a real deployment, add a secure backend, authentication, database, validated agronomy knowledge base, expert workflow, privacy controls and tested AI integrations.
