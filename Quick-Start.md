# Quick Start

Install from the MagicMirror `modules` directory:

```sh
git clone https://github.com/bwente/MMM-MessageCenter.git
cd MMM-MessageCenter
npm install --omit=dev
```

Add a compact inbox to `config/config.js`:

```js
{
  module: "MMM-MessageCenter",
  position: "top_right",
  config: {
    displayMode: "compact",
    compactMaxMessages: 3,
    pages: false
  }
}
```

Restart MagicMirror. From the mirror itself, send a test message:

```sh
curl http://127.0.0.1:8787/message \
  -H "Content-Type: application/json" \
  -d '{
    "id": "quick-start",
    "type": "test.message",
    "source": "quick-start",
    "title": "MessageCenter is ready",
    "body": "This message came through the local webhook.",
    "urgency": "attention",
    "retention": "untilViewed"
  }'
```

The webhook listens only on localhost by default. See [[Home Assistant
Examples]] before accepting requests from another device.

