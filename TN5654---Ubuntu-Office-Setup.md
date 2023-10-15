# TN5654 - Ubuntu Office Setup

## Prerequsites

* [ ] glibc2
  * $ `sudo apt install glibc-source`
* [ ] LibreOffice neuter
  * $ `whereis soffice`
    * If symlinked to LibreOffice, unlink:
      * $ `sudo unlink /usr/bin/soffice` (or wherever whereis indicated)
* [ ] Remove old or developer snapshot releases of OpenOffice


* [ ] Apache OpenOffice
 * Reference: [Apache](https://www.openoffice.org/product/linux.html) & [Liberian Geek](https://www.liberiangeek.net/2013/08/apache-openoffice-4-0-releasedheres-how-to-install-it-in-ubuntu/)
 * Download
    * http://www.openoffice.org/download/
