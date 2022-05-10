### Luci response

The event is called after the [miwifi.request](wiki/Services#send-request) service has been called.

An example of the event body when calling the `misystem/miwifi` method:
```json
{
    "event_type": "miwifi_luci",
    "data": {
        "device_id": "...",
        "type": "response",
        "uri": "misystem/miwifi",
        "request": {},
        "response": {
            "status": 0,
            "code": 0
        }
    },
    "origin": "LOCAL",
    "time_fired": "...",
    "context": {
        "id": "...",
        "parent_id": null,
        "user_id": null
    }
}
```

