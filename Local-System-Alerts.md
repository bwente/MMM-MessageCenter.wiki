# Local System Alerts

The Unix-domain socket accepts trusted newline-delimited JSON from monitoring
scripts on the mirror without opening a network port.

```js
transports: {
  unixSocket: {
    enabled: true,
    path: "/tmp/mmm-messagecenter.sock",
    mode: 0o600
  }
}
```

Example with `socat`:

```sh
printf '%s\n' '{"id":"system-network","type":"system.network","source":"system-monitor","title":"Network unavailable","body":"Connectivity has been unavailable for five minutes.","urgency":"attention","retention":"untilAcknowledged"}' \
  | socat - UNIX-CONNECT:/tmp/mmm-messagecenter.sock
```

Keep the actual disk, network, temperature, and service checks in separate
scripts or services. MessageCenter supplies transport, normalization,
presentation, and attention semantics while remaining hardware-independent.

