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

1. [libreoffice-help](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/libreoffice-help) *Should be deprecated in favor of upstream naming change `libreoffice-{still,fresh}-help`* *- PR Submitted*
1. [nlite](https://github.com/chocolatey/chocolatey-coreteampackages/tree/nlite/automatic/nlite) **- Blocked, see https://github.com/chocolatey/choco/issues/1221**
1. [ontopreplica](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/ontopreplica) *PR Submitted*
1. [PandaFreeAntivirus](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/PandaFreeAntivirus)
1. [pspp](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/pspp)
1. [rukerneltool](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/rukerneltool)
1. [scite4autohotkey](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/manual/scite4autohotkey)
1. [scribus](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/scribus)
1. [secret-maryo-chronicles](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/secret-maryo-chronicles)
1. [sidesync](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/sidesync)
1. [sweet-home-3d](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/sweet-home-3d)
1. [testdisk-photorec](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/testdisk-photorec)
1. [texmaker](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/texmaker)
1. [tor-browser](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/tor-browser) *- PR Submitted*
1. [universal-usb-installer](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/universal-usb-installer)
1. [virtualdub](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/virtualdub)
1. [vp8-vfw](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/vp8-vfw)
1. [x2go](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/x2go)
1. [x-moto](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/x-moto)
1. [xpdf-utils](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/automatic/xpdf-utils)