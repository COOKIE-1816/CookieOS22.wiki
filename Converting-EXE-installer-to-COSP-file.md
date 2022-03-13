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

# Install script
```batch
notepad install.cmd
```
All you have to do here is to edit `install.cmd` to call programSetup.exe
```batch
REM install.cmd
programSetup.exe
```

# Metadata
```batch
notepad index.meta
```
Example:
```json
{
	"name":"myPackage",
	"installer":"programSetup.exe",
	"dirs":[
		"%systemdrive%\\Program Files (x86)\\myProgram"
	]
}
```
If you do not understand, that's okay. I will explain... This file is in JSON format. Key `name` defines package name, `installer` defines installation script to be executed and `dirs` defines program directories to be saved. Do not forget: `\` is escape key. So you have to use `\\` as `\`.

# Compile to create COSP file
These files could be compiled by packer by running simple command.
```batch
REM change dir to source folder
cd "x:\Users\Administrator\Desktop\myPackage"

REM now compile
pkg-make
```