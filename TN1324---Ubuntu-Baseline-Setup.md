# TN1224 Ubuntu Baseline Setup

This will guide setup of base line Linux software for a new installation.

* [ ] Snap - ensure `snapd` is available
  * $ `sudo apt update`
  * $ `sudo apt install snapd`

* [ ] Chromium
  * Reference: [Linuxize](https://linuxize.com/post/how-to-install-chromium-web-browser-on-ubuntu-20-04/)
  * $ `sudo snap install chromium`

* [ ] WhatsApp
  * Reference: [Snap Craft](https://snapcraft.io/install/whatsapp-for-linux/ubuntu)
  * $ `sudo snap install whatsapp-for-linux`

* [ ] gcc & friends
  * If planning for any development
  * Reference: [Linuxize](https://linuxize.com/post/how-to-install-gcc-compiler-on-ubuntu-18-04/)
  * $ `sudo apt install build-essential`

* [ ] git & Glint
  * Reference: [G4G](https://www.geeksforgeeks.org/how-to-install-configure-and-use-git-on-ubuntu/)
  * $ `sudo apt-get install git'
  * Reference: [git-scm](https://glint.info/en/)
  * Reference: [SnapCr](https://snapcraft.io/glint)
  * `` click [Install]
  * $ `sudo snap install glint`

* [ ] Qt
  * For Qt Creator and Libraries
  * Download `qt-unified-linux-x64-4.?.?-online.run` from qt.io/download open source
  * $ `cd ~/Downloads`
  * $ `chmod 500 qt-`<tab>
  * $ `sudo ./qt-`<tab>
    * Enter email address and Lakewood password, Next>
    * Agree, enter company name or check no-company, Next>, Next>
    * Help or disable, Next>
    * _Installation_
      * to `opt\Qt` or alternative
      * First pass check Q6 6.? Development Environment
      * Agree, Next>
      * [Install]

