### Device blocking

Adding automation:
```yaml
- alias: MiWifi response
  mode: queued
  trigger:
    - platform: device
      device_id: ... # Device ID (It is the router)
      domain: miwifi
      type: response
  condition:
  - condition: template
    value_template: >
      {{ trigger.event.data.uri == "xqsystem/set_mac_filter" }}
  action:
    - service: persistent_notification.create
      data:
        message: "MiWifi Response"
        title: "{{ trigger.event.data }}"
```

To block the device, you will need to call the service:
```yaml
service: miwifi.request
data:
  ip_address: 192.168.31.1 # The IP address of the router.
  uri: xqsystem/set_mac_filter
  body:
    mac: 00:00:00:00:00:00 # MAC address of the device we are blocking
    wan: 0 # 0 - block, 1 - unblock
```

After completing the steps, you will receive an alert containing the response to your API request.