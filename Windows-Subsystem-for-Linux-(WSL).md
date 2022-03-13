Windows Subsystem for Linux (WSL) allows you to run linux directly in Windows. It is not installed by default, so to use it, you must [install]() it first

# Installing WSL
```batch
pkg-install wsl
```
Package `wsl` is located in `base` repo. However if you have this error
```
Pkg: Error: Package not found in any repo: 404
```
you have to [add]() `base` repo
```batch
repo-add base
```