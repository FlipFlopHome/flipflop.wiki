I will try to remember the steps I followed to setup the ESP8266 Toolchain on my Mac running OS X Yosemite.

I took the package from the following git repo: https://github.com/pfalcon/esp-open-sdk.git
Also there are some instructions to build the Toolchain.

I also used the following references:

http://www.esp8266.com/wiki/doku.php?id=setup-osx-compiler-esp8266

http://tuanpm.net/esp8266-development-kit-on-mac-os-yosemite-and-eclipse-ide/

My version of XCode: v6.3.2

Building
========

###Create a case-sensitive volume:
```bash
hdiutil create ~/Desktop/eos.dmg -volname "esp-open-sdk" -size 10g -fs "Case-sensitive HFS+"
hdiutil mount ~/Desktop/eos.dmg
cd /Volumes/esp-open-sdk
```

###For building under MacOS, I installed Homebrew:
Follow the instruction here:

http://coolestguidesontheplanet.com/installing-homebrew-os-x-yosemite-10-10-package-manager-unix-apps/

####Dependencies
```bash
brew install gnu-sed --with-default-names
brew tap homebrew/dupes
brew install gperf
brew install grep
brew install autoconf
brew install binutils (for gobjcopy)
brew install gawk (required overwriting the non-gnu awk in my case)
brew install autoconf
brew install wget
```

###Get the Compiler Toolchain
```bash
git clone https://github.com/pfalcon/esp-open-sdk.git --recursive
```
Note the –recursive option. This will force git to initialize modules.

####Patches
```bash
sed -i.bak '1s/^/gettext=\'$'\n/' crosstool-NG/kconfig/Makefile
sed -i.bak -e 's/[[:<:]]sed[[:>:]]/gsed/' Makefile
sed -i.bak -e 's/[[:<:]]awk[[:>:]]/\$(AWK)/' lx106-hal/src/Makefile.am
sed -i.bak 's/AM_PROG_AS/AM_PROG_AS\'$'\nAM_PROG_AR/' lx106-hal/configure.ac
```
####Then Build
```bash
make STANDALONE=n
```

You will most likely get an error during the first compilation pass.

If the error complain about the ptrdiff_t do the following:

in gmp.h at : ./crosstool-NG/.build/src/gmp-5.1.3/gmp-h.in
remove __need_size_t define and undef

```bash
make clean
make STANDALONE=n
```

