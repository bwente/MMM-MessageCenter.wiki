# MMM-Remote-Control Testing

MMM-MessageCenter accepts an explicit, calm allowlist of notifications from
MMM-Remote-Control. Operational control traffic is ignored.

Use the Remote Control notification action to send `MC_MESSAGE` with this
payload:

```json
{
  "id": "remote-test",
  "type": "test.notification",
  "source": "magicmirror.remote-control",
  "title": "Remote test",
  "body": "MessageCenter received this forwarded notification.",
  "urgency": "attention",
  "retention": "untilViewed"
}
```

To dismiss that message, send `MC_DISMISS_MESSAGE`:

```json
{
  "source": "magicmirror.remote-control",
  "id": "remote-test"
}
```

Do not broadly map `REMOTE_ACTION`, `REGISTER_API`, presence, brightness,
refresh, module visibility, or page-navigation events into the inbox. Those
events are controls rather than household messages.

