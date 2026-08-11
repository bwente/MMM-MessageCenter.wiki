# Home Assistant Examples

## Mirror configuration

To accept Home Assistant requests from the LAN, opt in explicitly and use a
strong bearer token:

```js
webhook: {
  host: "0.0.0.0",
  port: 8787,
  token: "GENERATE_A_STRONG_RANDOM_TOKEN"
}
```

Never expose this port directly to the internet.

## REST command

Keep the token in `secrets.yaml`:

```yaml
messagecenter_token: replace-with-a-strong-random-token
```

Define the command in Home Assistant configuration:

```yaml
rest_command:
  messagecenter:
    url: "http://MIRROR_HOST:8787/message"
    method: POST
    headers:
      authorization: "Bearer {{ messagecenter_token }}"
      content-type: "application/json"
    payload: "{{ payload }}"
```

## Appliance-complete action

```yaml
- action: rest_command.messagecenter
  data:
    payload: |-
      {
        "id": "dishwasher-{{ this.context.id }}",
        "type": "appliance.complete",
        "source": "home-assistant.smartthings",
        "title": "Dishwasher",
        "body": "The dishes are done",
        "urgency": "attention",
        "retention": "untilViewed",
        "timestamp": {{ (as_timestamp(now()) * 1000) | int }},
        "expires": {{ ((as_timestamp(now()) + 21600) * 1000) | int }}
      }
```

Stable `source` and `id` pairs update the same message. Use event-specific IDs
when every occurrence should remain as separate history.

