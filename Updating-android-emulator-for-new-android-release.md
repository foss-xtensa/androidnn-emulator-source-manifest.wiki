This is a step-by-step guide to building android emulator with XTSC cosimulation support based on the mainline emulator for new android release.

* find the branch that describes the mainline emulator for the new android release. This part is non-obvious. I use branch named emu-xx-release, but there's no correspondence between xx and android version.
* fetch branch that describes android emulator repo for the target release from the source ( https://android.googlesource.com/platform/manifest ), create yy-xtsc-cosim branch based on it.
* fix default remote location as in [this](https://github.com/foss-xtensa/androidnn-emulator-source-manifest/commit/1184f0f412a3c07392193500256a27d49ab0b7a2) patch.
* push new branch to github.
* follow steps to rebuild qemu from source using the branch that was just created:
```
mkdir emulator-rebuild
cd emulator-rebuild
repo init -u https://github.com/foss-xtensa/androidnn-emulator-source-manifest.git -b yy-xtsc-cosim
repo sync
```
* change source location for QEMU as in [this](https://github.com/foss-xtensa/androidnn-emulator-source-manifest/commit/fbb232e4b434bba97e97892f106eb56660a382dc) patch. Push updated branch to github.
* go to external/qemu, add remote at github ( https://github.com/foss-xtensa/androidnn-platform-external-qemu ), fetch a branch that will be forward-ported.
* create a new branch for the yy-xtsc-cosim from the current revision.
* forward-port changes from the selected branch to yy-xtsc-cosim. This is the creative part: QEMU gets changed, emulator build system gets changed. There's a good chance that forward-port/rebuild/test steps will need to be done in a loop a few times.
* push updated branch to github.
* build the emulator with ```./android/rebuild.sh --notests```

Built emulator binaries may now be used to update prebuilts/android-emulator repository:

* clone https://github.com/foss-xtensa/androidnn-platform-prebuilts-android-emulator
* create a branch yy-xtsc-cosim
* remove all files under linux-x86_64 from the new branch
* take a list of files from prebuilts/android-emulator/linux-x86_64 and copy listed files from external/qemu/objs to linux-x86_64
* commit the changes and record github.com/foss-xtensa/androidnn-platform-external-qemu version that was used to build new binaries
* push new branch back to github