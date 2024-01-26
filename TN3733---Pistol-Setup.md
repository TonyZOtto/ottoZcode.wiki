## ozCode TechNote 3733
# Pistol Setup

## Hardware
* Lenovo 
* Processor: Intel i3

## OS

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

- [ ] Chrome web browser
- [ ] Paragon Partition Manager
- [ ] TBD
- [ ] H:\Home2 