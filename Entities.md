| Entity ID                                        | Name              | Enabled | Description                                          |
| ------------------------------------------------ | ----------------- | :-----: | ---------------------------------------------------- |
| binary_sensor.miwifi_00_00_00_00_00_00_state     | State             | +       | Status of the integration connection to the device   |
| binary_sensor.miwifi_00_00_00_00_00_00_wan_state | Wan state         | +       | Wan port connection status                           |
| binary_sensor.miwifi_00_00_00_00_00_00_dual_band | Dual band         | -       | The state of the switch that turns on dual-band wifi (combines wifi networks into one) |
| button.miwifi_00_00_00_00_00_00_reboot           | Reboot            | +       | The button restarts the router                       |
| camera.miwifi_00_00_00_00_00_00_image            | Image             | -       | Displays the image of the router if it was possible to get an image from the router |
| device_tracker.miwifi_00_00_00_00_00_00          | -                 | +       | Devices connected to the router                      |
| light.miwifi_00_00_00_00_00_00_led               | Led               | +       | LED control (on, off)                                |
| select.miwifi_00_00_00_00_00_00_wifi_2_4_channel | Wifi 2.4G channel | -       | Allows you to change the channel of the 2.4G adapter |
