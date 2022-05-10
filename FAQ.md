**Q. Do I need to get telnet or ssh?**

**A.** Not. integration works through API


***


**Q. How often are states updated?**

**A.** The default is every 30 seconds, but this setting can be configured. It is not recommended to set less than 10 seconds.

***

**Q. Does the integration support routers connected in `repeater mode` or `access point mode`?**

**A.** Yes, the integration supports devices connected in `repeater mode` or `access point mode`. But to get the number of devices and their tracking, you will also need to connect and configure the parent router.

***

**Q. Can I use the router in `repeater mode` or `access point mode` without a parent MiWiFi device?**

**A.** It is possible with the `is_force_load` option enabled. But there is a limitation. You will not see IP, uptime, and connection type, but the name will be the mac-address.

***

**Q. Does Mesh support routers?**

**A.** Yes, they are supported.

***

**Q. Is a reboot required after changing the [PRO] settings?**

**A.** Not required, but desirable.

***

**Q. How are device manufacturers added?**

**A.** Device manufacturers are identified by part of the mac address. The list of parts is in the integration.
