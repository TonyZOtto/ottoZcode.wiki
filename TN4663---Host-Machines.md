## ozCode TechNote #4663
# Host Machines

## Hales

* HP EliteDesk 800
* Intel Core i5-6500T 
  * 2.50GHz 4 Core
  * L1 Data Cache: 4 * 128KB
  * L1 Instruction Cache: 4 * 128KB
  * L2 Cache: 4 * 1024KB
  * L3 Cache: 1 * 6MB
* 16GB RAM
* 1TB SSD - Model: HGST HTS725050A7E630
  1. BOOT 523MB FAT /dev/sda1 EFI-System
  2. 134MB /dev/sda2 Windows-Reserved
  3. 65GB NTFS /dev/sda3 'HalesWinSys' Basic-Data [423AC8E73AC8D8D5]
  4. 34GB NTFS /dev/sda4 'HalesHome2' Basic-Data [30BABEEFBABEB128]
  5. 401GB Ext4 /dev/sda5 'HalesNix` Linux-Filesystem Mount:Root 
        [1b4aa9dc-4f7c-43e5-b3e2-9130ffa98c79]
* Ubuntu 22.04.3 LTS
  * KDE Plasma 5.24.7
  * KDE Framework 5.92.0
  * KDE Qt 5.15.3



