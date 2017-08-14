Tested on Ubutnu 17.04:

* Install Ubuntu 16.04+ dependencies (from [seL4 wiki](https://wiki.sel4.systems/CAmkES#Build_dependencies): 
```
apt-get install git repo libncurses-dev python-pip libxml2-utils cmake ninja-build clang \
libssl-dev libsqlite3-dev libcunit1-dev gcc-multilib expect \
qemu-system-x86 qemu-system-arm gcc-arm-none-eabi binutils-arm-none-eabi
```
* Install Haskell stack: `curl -sSL https://get.haskellstack.org/ | sh`
* Install python dependencies: `pip install --user camkes-deps`
* Install repo tool `sudo apt install repo`
* Install Rustup: `curl https://sh.rustup.rs -sSf | sh`
* Setup rust:
```
rustup update nightly
rustup target add x86_64-rumprun-netbsd
rustup override set nightly
```
* ///Get libunwind: `sudo apt install libunwind-dev`
* Upgrade all your system packages:
```
sudo apt update
sudo apt upgrade
```
* Configure your github if you haven't done it before:
```
git config --global user.email "email@email.ab"
git config --global user.name "my name"
```
* If you have write access to Galois repository: 
```
repo init -u https://github.com/GaloisInc/camkes-manifest -m devel.xml -b devel
```
Otherwise: 
```
repo init -u https://github.com/GaloisInc/camkes-manifest -m devel-no-shh.xml -b devel
```
* `repo sync` (that will take some time)
* Select a target to make, for example `make x86_64_rumprun_rust_defconfig`
* `make silentoldconfig`
* `make`
