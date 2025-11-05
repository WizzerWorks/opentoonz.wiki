This page provides additional notes and instructions from the original [macOS build instructions](https://github.com/WizzerWorks/opentoonz/blob/master/doc/how_to_build_macosx.md).

# Dependencies

The additional instructions and tips found in this document are based on the following environment and dependencies: 

* Macbook Pro laptop, macOS Sonoma, Version 14.5
* Default brew installation, by default packages will be installed int "_/usr/local/Cellar/_"

# Details

## Clone OpenToonz and Configure Environment

These steps will put the OpenToonz repository under **$HOME/Documents**.

`````
cd ~/Documents
git clone https://github.com/opentoonz/opentoonz
cd opentoonz
git lfs pull
cd thirdparty/lzo
cp -r 2.03/include/lzo driver
cd ../tiff-4.0.3
./configure --disable-lzma && make && make install
`````
>[!Note]
> Skip '_git lfs pull_' step if you clone without Git LFS (see Troubleshooting below)

## Build OpenToonz

Create the build directory with the following:

`````
cd ~/Documents/opentoonz/toonz
mkdir build
cd build
`````

Include _libjpeg-turbo_ path to **PKG_CONFIG_PATH**

`````
export PKG_CONFIG_PATH="/usr/local/Cellar/jpeg-turbo/3.1.2/lib/pkgconfig:$PKG_CONFIG_PATH"
`````

Set up build environment using CMake

`````
cmake ../sources -DQT_PATH=$(brew --prefix qt@5)/lib -DQt5_DIR=$(brew --prefix qt@5)/lib/cmake/Qt5 -DCMAKE_PREFIX_PATH=$(brew --prefix qt@5)/lib/cmake/Qt5 -DWITH_TRANSLATION=OFF
make
`````

## Create the **stuff** Directory

If you have installed OpenToonz on the machine already, you can skip this. Otherwise, you need to create the _stuff_ folder with the following:

`````
cd ~/Documents/opentoonz
sudo mkdir /Applications/OpenToonz
sudo cp -r stuff /Applications/OpenToonz/OpenToonz_stuff
sudo chmod -R 777 /Applications/OpenToonz
`````

# Troubleshooting

## Git LFS Quota

Issue: [git clone fails while downloading Lz4](https://github.com/opentoonz/opentoonz/issues/6244)

When the Git LFS quota is exceeded, large files (such as the third-party libraries) can’t be downloaded.
The quota automatically resets on the 1st of each month. After that, cloning and downloading LFS files should work again.
And then again, it may not.

In the meantime, you can try cloning the repository without downloading LFS files

`````
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/Wizzerworks/opentoonz
`````

### Using Pre-built Third-Party Libraries

You may need to use precompiled libraries for a successful build. Instruction for downloading and installing these libraries can be found on the [Precompiled Third-Party Libraries for OpenToonz Build](https://github.com/andeon/opentoonz-thirdparty-libs/releases/tag/prebuilt-libs-v1) page.

Essentially

`````
cd ~/Documents/opentoonz
unzip ~/Downloads/thirdparty-libs.zip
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