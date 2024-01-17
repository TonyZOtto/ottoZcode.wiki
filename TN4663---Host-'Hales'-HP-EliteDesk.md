## TechNote 4663
# Host 'Hales' HP EliteDesk

## Hardware

* HP EliteDesk 800s Mini
* 16GB RAM (Short DIMM)
* 512GB SSD

## Partitions

* Boot: 500MB FAT32 Windows Boot Manager 
* Windows Reserved: 128MB [sda2]
* `HalesWinSys`: 60GB - NTFS Windows System [C:\ sda3]
* `HalesHome2`: 31GB - NTFS Home2 Data [H:\ sda4]
* `HalesNixSys`: 373GB - ext4 Ubuntu Studio root [sda5?]

## BIOS

* Boot Keys
  * Esc - BIOS/UEFI Setup
  * F9 - Boot Device Menu

