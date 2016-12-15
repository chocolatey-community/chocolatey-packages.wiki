The mission of this repository is to provide packages that are:

* **Stable**  
Current and earlier versions should generally work so you could depend on them. The most stable packages are those that are embedded (see [1.4.4](https://github.com/chocolatey/chocolatey-coreteampackages/wiki/Contributing-guidelines#114-embed-a-package-if-allowed)).
* **High quality**  
Packages should be resilient and should provide parameters if possible.
* **Free**  
Packages shold be generally usable by anybody without any special prerequisites.

## Priorities

To achieve above goals we are using the following priorities when adding new or maintaing existing packages:

1. Cross platform FOSS packages.
1. Windows only FOSS packages.
1. Freeware packages.
1. Commercial packages with unrestricted trials.

When packages have the same priorities, software with higher number of users will generally be considered more important.

Existing packages of the chocolatey user that no longer fit above principles will be unlisted, and will only continue to be updated when the original maintainer or a community member fixes the package.
