# camofox-browser

Anti-detection browser automation setup for Camoufox (Firefox fork with C++ fingerprint spoofing). Provides browser control tools for web scraping and automation on anti-bot sites.

## Topics
python, browser, automation, camoufox, scraping, anti-detection

## Setup

```bash
# Install the Camoufox browser plugin
npm install -g @askjo/camofox-browser

# The browser server auto-starts on localhost:9377
# Configure in your OpenClaw setup
```

## Usage

Camoufox is used via OpenClaw's browser tools:
- `!browse <url>` — open tab, return accessibility snapshot + screenshot
- `!screenshot <url>` — full-page screenshot
- `!search <query>` — Google search via Camoufox
- `!tabs` — list open tabs
- `!nav <tabId> <url>` — navigate existing tab

## About

Built with [OpenClaw](https://github.com/openclaw/openclaw) and [Camoufox](https://github.com/daijro/Camoufox). Camoufox is a Firefox fork with C++-level fingerprint spoofing — WebGL, AudioContext, navigator.hardwareConcurrency, WebRTC, and screen geometry are all patched at the native level.

## License

MIT License
