```
export ARCH=arm64
export CROSS_COMPILE=[path to toolchain]/bin/aarch64-linux-android-
make msmcortex-perf_defconfig
make O=out
```