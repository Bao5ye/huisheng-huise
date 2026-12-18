# Huisheng Huise v0.6.1 deployment

[Chinese and English overview](README.md) · [Browser demo](https://bao5ye.github.io/huisheng-huise/)

All editions have a six-role creator and a separate drawing-to-book workflow for ages 4–8. Obtain guardian consent and remove identifying details before sending drawings or text. Review generated pages with an adult.

## Windows 11

Extract the complete source archive and run `windows/Start.bat`. The standalone archive uses `TongHuiFang/`. To refresh an installed shortcut, exit the old app and run `Install.bat` from the new folder. Open Settings, enter your provider credentials, save and test. The Windows service protects saved credentials with DPAPI.

## Tencent Cloud static hosting

Upload `index.html`, `huakuang.html` and `config.js` from `static/static-site/` together. Keep your existing service URL on upgrades. An empty THF_API on a static host uses direct browser requests with the reader's own keys, subject to provider CORS support. Do not remember keys on a shared device. Direct mode uses device speech.

For shared use, first deploy both files from `static/cloud-function/thf-proxy/` using a supported Node.js runtime with global fetch (18 or later). Set the function handler to `index.main`. Use an HTTP route such as `/thf`, forwarding all subpaths and allowing GET, POST and OPTIONS. Allow time for image generation. Set ALLOW_ORIGIN to the exact website origin, without a trailing slash. Configure the service variables below. In config.js, set only the public route prefix, e.g. `window.THF_API = 'https://example.org/thf';`. Do not append /api. Never place provider keys in static files.

## Node.js

Deploy the entire `node-server/` folder. Set environment variables before running `node server.js` from that folder, or rebuild the Docker image using the included Dockerfile. No npm dependencies are required. Serve the application at the domain root behind HTTPS. The default PORT is 8080. Forward both HTML files, /config.js and /api/ routes. Configure a trusted proxy to overwrite X-Forwarded-For. Check /healthz. RATE_LIMIT_PER_HOUR defaults to 600 per IP on Node.js.

## Server or cloud function settings

| Variable | Purpose |
|---|---|
| DEEPSEEK_API_KEY | Writing, editing and guidance |
| ARK_API_KEY | Enable both vision and Seedream for the default drawing workflow |
| MINIMAX_API_KEY | Alternative illustrator for role-based books only |
| TENCENT_SECRET_ID and TENCENT_SECRET_KEY | Optional cloud narration. Without these, use device speech |
| ACCESS_CODE | Set a strong code before sharing a funded service. An empty value disables the check |
| ARK_CHAT_URL and ARK_URL | Optional vision and image generation endpoints |
| ARK_CHAT_MODELS and DEEPSEEK_MODELS | Optional comma-separated model allowlists. Include all selected IDs |
| DEEPSEEK_MODEL and DEEPSEEK_WRITE_MODEL | Optional role-based text and writing defaults |

## Upgrade check

1. Replace both HTML files and the backend together. Restart Node.js or publish the new cloud function. Clear stale CDN copies.
2. Open /api/status under the service prefix. Confirm version 0.6.1. Flags indicate configured credentials, not verified service access.
3. Enter the access code and visit both teacher roles. Open Magic Frame in the same tab. The per-role test calls chat models, including vision, but skips image generation.
4. Use a non-identifying sample to test a real page and speech if authorized. Provider charges may apply. A 404 on /api/ark/chat/completions or /api/ark/images/generations usually means an outdated backend or route prefix.

See [LICENSE.md](LICENSE.md) and [NOTICE](NOTICE) for noncommercial licensing and redistribution terms.
