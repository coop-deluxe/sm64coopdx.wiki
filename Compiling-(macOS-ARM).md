# macOS ARM:

⚠️ **This guide is not valid yet as sm64coopdx v1.0 has not dropped. We are just setting up the wiki pages.** ⚠️

⚠️ **You no longer need to compile the game just to play! With sm64coopdx v1.0, you are now able to download the game [here](https://github.com/coop-deluxe/sm64coopdx/releases/latest).** ⚠️

## Setup the environment

Follow the Homebrew installation instructions [here](https://brew.sh/), pasting the given line in Rosetta Terminal.

**TIP:** To make your life easier, add the following aliases to your .zshrc
```sh
alias ibrew="arch -x86_64 /usr/local/bin/brew"
alias iarch="arch -x86_64"
```

Start a terminal through Rosetta by running `arch -x86_64 zsh`. All commands in this tutorial must be run within this terminal.

## Download the source code

You can either download the source code for this project as a ZIP, or obtain it using `git clone`:
```sh
git clone https://github.com/coop-deluxe/sm64coopdx.git
cd sm64coopdx
```

## Install dependencies

After installing homebrew, enter this command in the Rosetta terminal to install packages necessary to build sm64coopdx:

```sh
/usr/local/bin/brew install make mingw-w64 gcc gcc@9 sdl2 pkg-config glew glfw3 libusb audiofile coreutils
```

### Disable ARM dependencies

You will need to disable glew and SDL2 if you have installed them using native brew. You can do this either by uninstalling them through native brew, or by temporarily renaming the symlinks in `/opt/homebrew/Cellar/[dependency]`. The build system will choke on ARM dependenices without even looking for compatible x86_64 dependencies.

## Copy baserom for sound address extraction

While the ROM is no longer needed for extracting any copyrighted assets, it is still needed for the audio part of the compilation.

Get your vanilla US Super Mario 64 8 MB Z64 format ROM file and rename it to `baserom.us.z64` before putting it in the root of the project (the same folder as the Makefile.)

If you have a ROM that matches the criteria above minus the file extension (if it's .v64 or .n64) then you can use this [online ROM byteswapper](https://hack64.net/tools/swapper.php) to convert it into the .z64 file format.

## Compilation

Finally, it's time to compile. in the terminal, navigate to the folder in which you cloned or downloaded sm64coopdx if you haven't already. Once you're there, run the following command:
```sh
gmake OSX_BUILD=1 TARGET_ARCH=x86_64-apple-darwin TARGET_BITS=64
```
OSX_BUILD must be specified to be 1, TARGET_ARCH must be x86_64-apple-darwin, and TARGET_BITS must be 64.

**NOTE:** You will be unable to build a native M1 build until this project is moved off of GCC 9. Running through Rosetta will work fine.

You can append [build flags](https://github.com/coop-deluxe/sm64coopdx/wiki/Build-Flags) to your make invocation for any needed changes.