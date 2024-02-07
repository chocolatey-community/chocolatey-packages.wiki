The following listed packages has been exempted and does not run through the Package Validator.
The exemption may have been to solve a temporary problem, and we collect the information about the exemption here.

| Package                                                                                    | Exempted By or Requested By | Exempted Reason |
|--------------------------------------------------------------------------------------------|-----------------------------|-----------------|
| [1password](https://community.chocolatey.org/packages/1password/6.8.496)                   | AdmiringWorm                | Require a reboot after installing dependencies |
| [calibre](https://community.chocolatey.org/packages/calibre/6.2.1)                         | TheCakeIsNaOH               | [Software requires Windows 10 or newer](https://calibre-ebook.com/new-in/fifteen) |
| [clipboardfusion](https://community.chocolatey.org/packages/clipboardfusion/5.0)           |                             | Requires dotnet4.6 and reboot to successfully install silently |
| [composer](https://community.chocolatey.org/packages/composer/5.0.0)                       | johnstevenson               | PHP install prevents this from finishing successfully in the test environment |
| [Cygwin](https://community.chocolatey.org/packages/Cygwin/2.6.0.20161207)                  | ferventcoder                | Please exempt this package from the verifier. It installs properly but there are other issues when it attempts to use mirrors. |
| [displayFusion](https://community.chocolatey.org/packages/displayFusion/8.1.2)             | keithlammers                | Hello! I had asked for an exception on the automated testing due to issues with the automated environment not having .NET 4.6. Even though I have .NET 4.6 as a dependency, it still fails automated testing, when testing manually works fine. I had confirmed this issue with Rob in Gitter a couple of months back and he suggested asking for an exception due to the issue. Can you please review again? |
| [dropbox](https://community.chocolatey.org/packages/dropbox/35.4.20).                      |                             | Requires kb2919355 and a reboot to install successfully. |
| [Everything](https://community.chocolatey.org/packages/Everything/1.4.1867.20170417)       | AdiringWorm                 | Won't run on the automated test environment. |
| [flightgear](https://community.chocolatey.org/packages/flightgear/2016.4.1)                | gep13                       | Dependencies require reboot, therefore exemption required |
| [gitextensions](https://community.chocolatey.org/packages/gitextensions/2.50.2)            |                             | Requires a reboot between dependencies. |
| [iTunes](https://community.chocolatey.org/packages/iTunes/12.11.3.17)                      | flcdrg                      | Requires Windows 10 |
| [jenkins](https://community.chocolatey.org/packages/jenkins/2.235.5)                       | Pauby                       | This requires Java 1.8 or 11 which hasn't been added as a dependency (due to the numerous flavours of Java out there). |
| [libreoffice-still](https://community.chocolatey.org/packages/libreoffice-still/6.0.7)     | wget                        | Dependency requires a reboot. |
| [logfusion](https://community.chocolatey.org/packages/logfusion/5.1.0)                     | keithlammers                | Requires dotnet4.6.1 |
| [mkdocs](https://community.chocolatey.org/packages/mkdocs/0.16.0)                          | pascalberger                | Python is bypassing verifier, so this package will need to as well. |
| [mkdocs-material](https://community.chocolatey.org/packages/mkdocs-material/0.2.4)         | pascalberger.               | Dependent package is by-passing verifier, so this package needs the same. |
| [paint.net](https://community.chocolatey.org/packages/paint.net/4.0.20.20180112)           |                             | Due to dependency on .Net Framework 4.7.1, this needs to be exempted from installation testing. |
| [PDFCreator](https://community.chocolatey.org/packages/PDFCreator/4.0.3)                   | AdmiringWorm                | A reboot is required after installing the dotnet4.7.2 dependency |
| [python](https://community.chocolatey.org/packages/python/3.4.4)                           |                             | Python3 is bypassing verifier, so this package will need to as well. |
| [python3](https://community.chocolatey.org/packages/python3/3.0.1)                         |                             | Needs to install some Windows updates if they are missing, however it doesn't know how to do that. The exit code is 23, which is a CRC error, so it is technically probably not even correct - https://msdn.microsoft.com/en-us/library/windows/desktop/ms681382(v=vs.85).aspx |
| [smartftp](https://community.chocolatey.org/packages/smartftp/10.0.2973.0)                 |                             | Software requires Windows 10 or later. |
| [SourceTree](https://community.chocolatey.org/packages/SourceTree/2.6.9)                   | pascalberger.               | Please exempt from testing as dotnet4.7.1 which it depends on is also exempted. |
| [tortoisesvn](https://community.chocolatey.org/packages/tortoisesvn/1.11.0.28416)          | AdmiringWorm.               | Requires a reboot after installing dependencies. |
| [vagrant](https://community.chocolatey.org/packages/vagrant/2.4.0)                         | jpruskin.                   | Package may require a reboot |
| [virtualbox](https://community.chocolatey.org/packages/virtualbox/5.1.30)                  | AdmiringWorm.               | Unknown failure in the test environment. |
| [voicebot](https://community.chocolatey.org/packages/voicebot/3.1)                         |                             | Requires dotnet4.6 and a reboot to successfully install silently |
| [vscode.install](https://community.chocolatey.org/packages/vscode.install/1.50.1)          |                             | Requires `dotnet4.5.2` package which in turn requires a reboot. |
