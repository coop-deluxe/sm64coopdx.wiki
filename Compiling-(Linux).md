# Linux:

## Download the source code

You can either download the source code for this project as a ZIP, or obtain it using `git clone`:
```sh
git clone https://github.com/coop-deluxe/sm64coopdx.git
cd sm64coopdx
```

## Install dependencies

The build system has the following package requirements:

* python3 >= 3.6
* libsdl2-dev
* libglew-dev
* git
* libcurl
* zlib

### Debian / Ubuntu - targeting 64 bits
```sh
sudo apt install build-essential git python3 libglew-dev libsdl2-dev libz-dev libcurl4-openssl-dev
```
### Debian / Ubuntu - targeting 32 bits
```sh
sudo apt install build-essential git python3 libglew-dev:i386 libsdl2-dev:i386 libz-dev:i386 libcurl4-openssl-dev:i386
```
### Fedora - targeting 64 bits
```sh
sudo dnf install make gcc python3 glew-devel SDL2-devel zlib-devel libcurl-devel
```
### Fedora - targeting 32 bits
```sh
sudo dnf install python3.i686 glew-devel.i686 SDL2-devel.i686 zlib-devel.i686 libcurl-devel.i686
```
### Arch Linux / SteamOS
```sh
sudo pacman -S base-devel glibc linux-api-headers python sdl2 glew zlib libglvnd libcurl-compat
```

## Compilation

Finally, it's time to compile. in the terminal, navigate to the folder in which you cloned or downloaded sm64coopdx if you haven't already. Once you're there, run the following command:
```sh
make -j
```
You can append [build flags](https://github.com/coop-deluxe/sm64coopdx/wiki/Build-Flags) to your make invocation for any needed changes.