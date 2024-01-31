## ozCode TechNote 3733
# Pistol Setup

## Hardware
* Lenovo V15 G4 IRU
  * Product # 83A100EGUS
  * Model #83A1
  * Support: V15 G4 IRU Type:83A1
  * Serial #PF4MJQBD
  * BIOS Version: MCCN24WW 9/4/23, UEFI mode
  * SKU: LENOVO_MT_83A1_BU_idea_FM_V15 G4 IRU


* Processor: Intel Core i3-1315u
  * 1.200 GHz
  * 6 cores
  * 8 logical processors
* Memory
  * Physical: 24GB DDR4
  * Virtual: 28GB
  * Page File: 4GB C:\pagefike.sys
* Storage
  * 465GB SSD _???_
    * Kensington #SNV251000G

## OS
* Microsoft Windows 11 Pro
  * v10.0 Build 22621


## Bloatware

* Remove
  - [ ] McAfee Antivirus
    * &windows; Add or Remove Programs in Control Panel
      * Locate McAfee, ..., Uninstall (Agree)  
  - [ ] Microsoft Edge
    * > regedit
      * HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\Microsoft Edge
      * Change NoRemove to 0
      * Note Install location: C:\Program Files (x86)\Microsoft\Edge\Application
    * &windows; Add or Remove Programs in Control Panel
      * Locate Microsoft Edge, ..., Uninstall (Agree three ways)
    * If that doesn't work, go to install location and delete/rename the application
  - [ ] M$ Office preview

## Initial Setup

### Baseline Software
- [ ] Chrome web browser
- [ ] Paragon Partition Manager
- [ ] TBD
- [ ] S:\Home2

### Disk Partitions
1. GPT Reserved 
2. GPT Reserved SYSTEM_DRV 260MB
3. [ ] PistolWinSys 250GB NTFS C:\
4. [ ] PistolHome 32GB NTFS shared S:\ /home/shared
5. [ ] PistolUStud 183GB ext4 root 
6. GPT Reserved WINRE_DRV 2GB NTFS

## Development Environment

### Windows
- [ ] Qt6 Bare-bones Install
  * 
* OpenCV4 
  - [ ] Windows binaries
  - [ ] Build from Source: TNTBD

### Ubuntu Studio
- [ ] Qt6 Full Install
