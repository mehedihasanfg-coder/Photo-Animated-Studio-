# Photo Animation Studio

An iPhone-first Progressive Web App foundation for portrait animation.

## Current build
- Responsive iPhone interface
- Local photo selection and preview
- File selection for JPEG, PNG, WebP, HEIC, HEIF and AVIF
- Start, Pause/Resume and Stop controls
- Animation sequence specification
- PWA manifest, app icon and service worker

**AI generation is not connected yet.** The Start button intentionally does not upload the selected photo. A secure backend, provider credentials, temporary media handling and a tested driving-motion video must be configured first.

## Privacy
- Never commit personal photographs, generated videos, API keys or credentials.
- This repository is public. GitHub Pages frontend code is public too.
- Provider API keys must only be stored as server-side secrets.
- Verify provider-side retention settings before sending real portraits.
- Use only photos you own or have permission to animate.

## GitHub Pages
In repository Settings > Pages, select GitHub Actions as the deployment source. The workflow publishes the repository root.
Expected site: https://mehedihasanfg-coder.github.io/Photo-Animated-Studio-/

## Planned architecture
- Frontend: static HTML/CSS/JavaScript on GitHub Pages.
- Backend: Cloudflare Worker, deployed separately.
- AI adapter: server-side portrait animation provider.
- Temporary media: private storage with explicit expiration and deletion.
- Output: MP4, targeting 1080p when supported.

## Animation target
Four 30-second head movements (120 seconds total), plus two eye-blink groups of 5–8 blinks. The exact motion needs a tested driving clip or frame-controlled pipeline. Output quality depends on source photo quality and model capability.

No build step is required for the current frontend.