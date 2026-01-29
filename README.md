# Fix Wi-Fi RFKill Hard Block on Dell Latitude E6430

## Overview
This repository documents a solution for a persistent Wi-Fi **RFKill hard block** issue on **Dell Latitude E6430** laptops running **Zorin OS 18 Core (64-bit)** with the **Broadcom BCM4313** wireless adapter.  

(The issue is caused by the `dell_rbtn` kernel module incorrectly enforcing a hardware block, preventing Wi-Fi and Bluetooth from enabling, while Ethernet functions normally.)

---

## Environment (Personal setup)
- **Device:** Dell Latitude E6430  
- **CPU:** Intel Core i7 (3rd Gen)  
- **RAM:** 16 GB  
- **OS:** Zorin OS 18 Core (64-bit)  
- **Wireless Adapter:** Broadcom BCM4313 (`14e4:4727`)  

---

## Problem
After a fresh installation of Zorin OS 18, Wi-Fi and Bluetooth were **hard blocked** (`rfkill list` showed `Hard blocked: yes`).  

Attempts to enable Wi-Fi via GUI, Fn key, BIOS, driver reinstallation, and live USB boot did **not** resolve the issue.

---

## Steps Attempted Before Fix
1. Reinstalled OS from USB  
2. Verified BIOS WLAN settings  
3. Tried hardware/Fn key toggles  
4. Installed Broadcom STA driver (`bcmwl-kernel-source`)  
5. Booted live USB to check rfkill  
6. Observed persistent hard block despite Ethernet working  

---

## Solution
The issue is resolved by **disabling the Dell platform module `dell_rbtn`**.

---

## Steps 
 ## 1. **Blacklist the module (persistent fix)**
```bash
echo "blacklist dell_rbtn" | sudo tee /etc/modprobe.d/blacklist-dell-rbtn.conf
```
## 2. **Remove the module from the running kernel**
```bash
sudo modprobe -r dell_rbtn
```
## 3. **Unblock all radios**
```bash
sudo rfkill unblock all
```
## 4. **Reboot**
```bash
reboot
```
## 5. **Verify Wi-Fi/BT status**
```bash
rfkill list
```
(Expected: Wi-Fi and Bluetooth should show Hard blocked: no)
