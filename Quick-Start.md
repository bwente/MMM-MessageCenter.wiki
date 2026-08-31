# Quick Start

MMM-MessageCenter 0.3.0 requires MagicMirror² 2.37.0 or newer and follows its
supported Node.js range: Node 22.21.1 or newer in the Node 22 series, or Node 24
and newer.

Install from the MagicMirror `modules` directory:

```sh
git clone https://github.com/bwente/MMM-MessageCenter.git
cd MMM-MessageCenter
npm install --omit=dev
```

Add a minimal recent-message list to `config/config.js`:

```js
{
  module: "MMM-MessageCenter",
  position: "top_right",
  config: {
    displayMode: "line",
    maxVisibleMessages: 3,
    lineShowBody: false,
    showControls: false,
    showSummary: false,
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

## Display choices

- `line` is the quietest option for a normal mirror region. It shows a
  priority edge, title, and time on a transparent row. Set `lineShowBody: true`
  to add one truncated body line. Images and controls are intentionally omitted.
  The example also hides the unread/total summary for a quieter non-interactive
  display. Keep `showSummary: true` when the total count is useful.
- `compact` shows small cards with body text, source labels, and image
  thumbnails.
- `page` is the complete inbox with history, images, and optional controls.

All three modes use the same retained message queue. Limiting what is visible
does not delete older messages. Use `maxVisibleMessages` to set the visible
count in any mode; compact and line modes default to three when it is omitted.

Line mode remains transparent by default. If a particular layout needs more
contrast, add this optional rule to `css/custom.css`:

```css
.MMM-MessageCenter {
  --message-center-line-background: rgba(0, 0, 0, 0.35);
}
```

## Language, locale, and time

MessageCenter includes English, German, Spanish, and French interface text. It
uses MagicMirror's global `language`, `locale`, and `timeFormat` settings, so no
module-specific language configuration is needed. Message titles and bodies
sent by users or integrations are displayed exactly as supplied and are not
translated.
