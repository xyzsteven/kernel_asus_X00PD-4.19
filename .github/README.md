# Linux 4.19 for the ASUS ZenFone Max M1 (X00P / X00PD)

An **experimental** 4.19.325 kernel for the ASUS ZenFone Max M1 (ZB555KL, MSM8937 + PMI8940).
It combines the [Mi-Thorium](https://github.com/Mi-Thorium/kernel_msm-4.19) 4.19 kernel with the X00P drivers of
[danascape/linux-asus-X00P-4.19](https://github.com/danascape/linux-asus-X00P-4.19), and runs with vendor
blobs made for the stock 3.18 kernel.

> [!WARNING]
> This kernel has only been tested on one device. Use it at your own risk.

## Status

Tested on Nusantara Project Android 10 with SELinux enforcing.

| Feature | Status |
|---|---|
| Boot, display, touch, GPU | Working |
| Wi-Fi, mobile data | Working |
| Phone calls | Working |
| Speaker, microphone, Bluetooth audio | Working |
| Front and rear camera, photo and video, torch | Working |
| Fingerprint, sensors | Working |
| micro SD | Working |
| Suspend | Working |
| GPS | Not verified |
| Calls over Bluetooth, wired headset, Wi-Fi hotspot | Not tested |

## Branches

- `x00pd-4.19`: without root
- `x00pd-4.19-ksu`: the same kernel with KernelSU-Next (legacy)

## Main changes

- **Device:** add the X00P device tree, and append only that device tree to the image.
- **Touch:** cut the controller power while the screen is off, and never update its firmware at boot.
- **CPU clock:** keep the cluster on while its clock changes, which fixes a sudden restart, and use the rate the PLL really produces.
- **Camera:** port the X00P changes to the legacy camera stack, and bring back the ION cache commands the old HAL needs.
- **Video:** use the 3.18 V4L2 control IDs and buffer flags expected by the vendor encoder.
- **GPU:** support the older A5xx firmware.
- **Wi-Fi:** accept the found network message of the older firmware, so known networks are found with the screen off.
- **Bluetooth:** accept the tty calls of the Bluetooth HAL on the SMD ports.
- **Storage:** add the micro SD host at probe, and do not scale the bus clock.
- **Crashes:** keep the log over a reboot, and disable the Qualcomm download mode by default.

## ROM requirements

A ROM made for the 3.18 or 4.9 kernel does not work with this kernel unchanged. It needs the `qrtr-ns`
service, the netlink rmnet driver in `netmgr_config.xml`, a later start of `netmgrd`, and extra SELinux
rules. See the `nad-10-4.19` branch of the device and vendor repositories.

## Building

The tested build uses AOSP Clang r416183b (12.0.5) and the LineageOS GCC 4.9 toolchains
for arm64 and arm. With all of them in your `PATH`:

```sh
MAKE_ARGS="O=out ARCH=arm64 CC=clang CLANG_TRIPLE=aarch64-linux-gnu- \
  CROSS_COMPILE=aarch64-linux-android- CROSS_COMPILE_ARM32=arm-linux-androideabi-"

make $MAKE_ARGS vendor/X00P_defconfig
make $MAKE_ARGS -j"$(nproc)"
```

The image is written to `out/arch/arm64/boot/Image.gz-dtb`.

## Credits

- [Mi-Thorium](https://github.com/Mi-Thorium) for the MSM8937 4.19 kernel, device trees, and the audio, camera and Wi-Fi drivers
- [danascape](https://github.com/danascape) (StormBreaker) for the X00P 4.19 and 4.9 kernel trees
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) for the root variant
- ASUS, Qualcomm / Code Aurora Forum, and the Linux kernel community
- [Claude](https://claude.com/claude-code) by Anthropic for help with debugging, development and documentation

## License

GPL-2.0, see [COPYING](../COPYING).
