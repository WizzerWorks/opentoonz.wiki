This page provides additional notes and instructions from the original [macOS build instructions](https://github.com/WizzerWorks/opentoonz/blob/master/doc/how_to_build_macosx.md).

# Dependencies

The additional instructions and tips found in this document are based on the following environment and dependencies: 

* Macbook Pro laptop, macOS Sonoma, Version 14.5
* Default brew installation

# Troubleshooting

## Git LFS Quota

Issue: [git clone fails while downloading Lz4](https://github.com/opentoonz/opentoonz/issues/6244)

When the Git LFS quota is exceeded, large files (such as the third-party libraries) can’t be downloaded.
The quota automatically resets on the 1st of each month. After that, cloning and downloading LFS files will work again.

In the meantime, you can try cloning the repository without downloading LFS files

`````
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/Wizzerworks/opentoonz
`````

## Locating brew Packages

You can determine which packages have been installed with brew by using

`````
brew list
`````

Then you can find out the directory location for any given package with

`````
brew list <package>
`````

For example, to find out where the Qt5 libraries are located, use "_brew list qt@5_".

# Resources