When migrating a package from an existing Chocolatey Package Repository, there are a number of things that need to be done.  These set of guidelines list the things that should be done during that process to ensure that it goes as smoothly as possible.

1. Make sure to contact the existing package maintainer to ensure that they are on-board with migrating the package to this repository.
1. Create a PR to the existing Chocolatey Package Repository to remove the package.  This will include:
  * Deleting all package source files.
  * If the package is using ketarin:
    * Remove the ketarin.*.xml file.
    * If the _output folder is checked into the repository, delete the folder associated with the package.
  * Leave the icon used by the package in place, this will mean that old package versions will still have a valid URL.
1. Create a PR to this repository for the package with the following notes:
  * Collect all relevant package data and put it in this repositry. Without any changes make first commit. This represent original package from remote repository.
  * Following all guidelines listed [here](https://github.com/chocolatey/chocolatey-coreteampackages/wiki/Contributing-guidelines).
1. Discuss with the existing maintainer if they want to remain a package maintainer.  If not, remove the maintainer from the nuspec file, and from chocolatey.org for that package.
1. Add the chocolatey user as a maintainer in both the nuspec and on chocolatey.org.
1. Once the PR to the existing Chocolatey Package Repository has been merged, the PR to this repository can be merged.
1. If there are existing issues/PR's on the existing package repository for the package being migrated, these should be transferred/linked to this repository, and worked on here.


### Packages not migrated

Currently the following packages have not been migrated to AU, any help in migrating these packages will be greatly appreciated.

* [bitdefender-usb-immunizer](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/bitdefender-usb-immunizer)
* [cameyo](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/cameyo)
* [djv](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/djv)
* [flashplayerppapi](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/flashplayerppapi)
* [Ghostscript](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/Ghostscript)
* [Ghostscript.app](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/Ghostscript.app)
* [haali-media-splitter](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/haali-media-splitter)
* [ietester](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/ietester)
* [iTunes](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/iTunes) *PR Submitted*
* [keepass-classic](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/keepass-classic)
* [keepassx](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/keepassx)
* [keyfinder](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/keyfinder)
* [kingsoft-office-free](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/kingsoft-office-free) *Should be deprecated in favor of upstream name change*
* [libreoffice-help](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/libreoffice-help) *Should be deprecated in favor of upstream naming change `libreoffice-{still,fresh}-help`*
* [nlite](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/nlite)
* [no-ip-duc](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/no-ip-duc)
* [ontopreplica](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/ontopreplica)
* [OpenSSL.Light](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/OpenSSL.Light)
* [PandaFreeAntivirus](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/PandaFreeAntivirus)
* [partitionassistant](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/partitionassistant)
* [partitionassistantlite](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/partitionassistantlite)
* [partitionmasterfree](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/partitionmasterfree)
* [patch-my-pc](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/patch-my-pc)
* [picard](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/picard)
* [pspp](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/pspp)
* [pyhoca-gui](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/pyhoca-gui)
* [python2-x86_32](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/python2-x86_32)
* [python3-x86_32](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/python3-x86_32)
* [python-x86_32](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/python-x86_32)
* [renamemaster](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/renamemaster)
* [rukerneltool](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/rukerneltool)
* [scite4autohotkey](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/scite4autohotkey)
* [scribus](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/scribus)
* [secret-maryo-chronicles](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/secret-maryo-chronicles)
* [sidesync](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/sidesync)
* [sweet-home-3d](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/sweet-home-3d)
* [testdisk-photorec](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/testdisk-photorec)
* [texmaker](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/texmaker)
* [tipp10](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/tipp10)
* [tor-browser](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/tor-browser) *PR Submitted*
* [tuniac](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/tuniac)
* [universal-usb-installer](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/universal-usb-installer)
* [virtualdub](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/virtualdub)
* [vp8-vfw](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/vp8-vfw)
* [wesnoth](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/wesnoth)
* [x2go](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/x2go)
* [x-moto](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/x-moto)
* [xpdf-utils](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/xpdf-utils)
* [yumi](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/yumi) *PR Submitted*