All packages in this repo should be in conformity with the [official package creation guidelines](https://github.com/chocolatey/chocolatey/wiki/CreatePackages).

# Source Files

* Consider installing the [EditorConfig](http://editorconfig.org/) plugin for your favorite editor.
* Note the part about [character encodings](https://github.com/chocolatey/chocolatey/wiki/CreatePackages#character-encoding) of the official guidelines and make sure you always use UTF-8 for the *.nuspec and *.ps1 files and not any other legacy encodings.
* Indentation for `*.nuspec` and `*.ps1` files: 2 spaces

# Package icons

* When it comes to package icons, follow the package icon guidelines and use http://cdn.rawgit.com/chocolatey/chocolatey-coreteampackages/{{commitHash}}/icons/{{packageID}}.{{fileExtension}} as iconUrl. Replace `{{commitHash}}` with the actual hash of the commit where you added the icon. This makes necessary that adding packages to the repository consists of at least two commits (one for adding the icon and another for the iconUrl, using the previous commit hash as part of the iconUrl).
* The file name of the icon should be the same as the package ID. If the icon is already available in the repository, use the existing one instead. Don’t put duplicate icons into the repository.
* Updating icons also requires to update the commit hash in the iconUrl, otherwise it will still point to the older version of the icon.

# Automatic packages

* Refer to https://github.com/chocolatey/chocolatey/wiki/AutomaticPackages for a guide on how to create automatic packages.
* If you want to add an automatic package to this repository, export its Ketarin job to `automatic/{{packageID}}/{{packageID}}.ketarin.xml`.