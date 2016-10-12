## When taking a dependency on an extension, specify the minimum version 

Without this, any version satisfies the dependency. That means unless someone upgrades the extension outside of their process or incidentally install some package that uses newer version explicitelly set, it will not automatically upgrade to the latest version.
