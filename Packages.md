# Package files
Packages are stored in `.cosp` files. Package files contains metadata (`index.meta`) and some contains installation script. 

# Installing package
Packages should be installed clicking package file twice. Or by running this command to install from file. 
```batch
pkg-import X:\Users\Administrator\myPackage.cosp
```
You can also install package from the internet
```batch
pkg-install myPackage
```

# Uninstalling package
You may be about to uninstall package sometimes. 
```batch
pkg-uninstall myPackage
```

# Manage repositories listed
You can add repository
```batch
repo-add myRepository
```
Or remove it
```batch
repo-remove myRepository
```