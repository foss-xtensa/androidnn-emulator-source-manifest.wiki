To rebuild android emulator with XTSC cosimulation do the following:
```
mkdir emulator-rebuild
cd emulator-rebuild
repo init -u https://github.com/foss-xtensa/androidnn-emulator-source-manifest.git -b 10-xtsc-cosim
repo sync
cd external/qemu
./android/rebuild.sh --notests
```
- at this point new android emulator binaries are located in objs