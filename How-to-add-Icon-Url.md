You got two suggested options to add an icon to the the iconUrl element in the package nuspec file.

## Add the rawgit url to the package nuspec file by hand

1. Download and save the icon in the icons folder.
2. Add and Commit the icon.
3. Run the following to get the commit hash: `git log -1 --format="%H" [optional path to icon if not last commit]`
4. Follow the described steps to obtain the rawgit url described here: [[How to add icon to rawgit]]
5. Type (or paste) the resulting cdn.rawgit url obtained from the previous step to the `<iconUrl>URL_GOES_HERE</iconUrl>` location in the package nuspec file.

## Add the rawgit url to the package nuspec using a powershell script

1. Download and save the icon in the icons folder.
2. Run the following powershell script located in the [setup](https://github.com/chocolatey/chocolatey-coreteampackages/tree/master/setup) directory: `.\Update-IconUrl.ps1 packageName [-IconName optionalIconName]`
3. All done