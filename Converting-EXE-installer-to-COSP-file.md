If you are going to install some external software which has no repository or isn't CookieOS Package, you are able to create package from EXE installer.
> **WARNING:** Be always sure to make this operation is legal reading it's license. We are not responsible for any kind of law violation.

# Preparing to create package
Create a new folder. This folder will be used as package file root. Then copy/move EXE installer to your folder.
```batch
mkdir myPackage
copy X:\Users\Administrator\Downloads\programSetup.exe myPackage
cd myPackage
```
You will also need to create some file. I mean metadata stored in `index.meta` file and install script.
```batch
echo > index.meta
echo > install.cmd
```