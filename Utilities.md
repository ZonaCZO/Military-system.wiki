# Useful Utilities

The OTS package includes additional scripts to extend functionality.

## 1. GPS Tracker
Background process for tracking unit positions.
* **Run:** `bg tracker`
* **Description:** Sends player coordinates and their 2-letter callsign to the network every 3 seconds. Useful for creating a tactical map at the base.

## 2. Dead Drop
System for exchanging information via physical media (floppy disks). Used if radio channels are monitored or for transferring secret data by spies.
* **Encryption:** Uses RC4 encryption with a key. Without the key, the disk content is unreadable ("garbage data").
* **Functions:** Read, Write, Wipe Disk.

# 3. Burner (Disk Factory)

**Burner** is a utility for mass-producing installation media (floppy disks).

In combat situations, manually installing software via `wget` on 10-20 tablets takes too much time. **Burner** allows you to write all necessary files to a single "Master Disk" and generate an auto-installation script.

## ⚙️ Features
* **Mass Deployment:** Create installation disks for instant setup of new devices.
* **Auto-Installer:** Generates a script that automatically copies files and reboots the device.
* **Disk Management:** Format and rename floppy disks.

