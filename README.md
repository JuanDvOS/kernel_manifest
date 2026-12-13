# Moto G71 5G (`corfur`) Linux 6.1 kernel manifest

This experimental branch includes the malmo GPU firmware changes and [KernelSU v3.3.2](https://github.com/tiann/KernelSU/releases/tag/v3.3.2) built into the image. Sync the full KernelSU history for version detection.

Pinned kernel and module sources for the Motorola Moto G71 5G (`corfur`, Snapdragon 695 / SM6375), based on Motorola `MMI-W1UOS36H.35-39-7` (Linux 6.1.145) and [Motorola-Sedona61](https://github.com/Motorola-Sedona61/kernel_manifest).

```sh
mkdir corfur-kernel
cd corfur-kernel
repo init -u https://github.com/JuanDvOS/kernel_manifest.git -b lineage-24.0-malmofw-kernelSU
repo sync -c -j8
./build.sh CORFUR --llvm /path/to/llvm-18/bin
```

Outputs are written under `prebuilt/CORFUR/6.1/`.
