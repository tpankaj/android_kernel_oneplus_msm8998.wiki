# Build Instructions
```
export ARCH=arm64
export CROSS_COMPILE=[path to toolchain]/bin/aarch64-linux-android-
make O=out msmcortex-perf_defconfig
make O=out
```

# Boot Image Patching Instructions
```
cp boot.img [path to AIK]
cd [path to AIK]
sudo ./unpackimg.sh boot.img
sudo cp [path to kernel binary]/Image.gz-dtb split-img/boot.img-zImage
sudo ./repackimg.sh --original
fastboot flash boot image-new.img
```
