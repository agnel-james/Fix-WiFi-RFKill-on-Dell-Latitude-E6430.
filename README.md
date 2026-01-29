# Fix-WiFi-RFKill-on-Dell-Latitude-E6430.
Fix for Wi-Fi RFKill hard block on Dell Latitude E6430 running Zorin OS 18 (64-bit) with Broadcom BCM4313. The issue is caused by the dell_rbtn kernel module falsely blocking wireless. Solution blacklists and removes the module, unblocks radios, and reboots. Tested only on E6430.not tested on other devices
