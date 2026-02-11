# Useful Utilities

The OTS package includes additional scripts to extend functionality.

## 1. GPS Tracker
Background process for tracking unit positions.
* **Run:** `bg tracker`
* **Description:** Sends player coordinates and their 2-letter callsign to the network every 3 seconds. Useful for creating a tactical map at the base.

## 2. Dead Drop
System for exchanging information via physical media (floppy disks). Used if radio channels are monitored or for transferring secret data by spies.
* **Encryption:** Uses XOR encryption with a key. Without the key, the disk content is unreadable ("garbage data").
* **Functions:** Read, Write, Wipe Disk.

## 3. Burner (Installer)
Utility for quickly preparing tablets for new recruits.
* Allows copying `rebel.lua` and `tracker.lua` to a disk and creating an auto-install file.
* Simply insert the disk into a new tablet, turn it on, and the programs will install automatically.