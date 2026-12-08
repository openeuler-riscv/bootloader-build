# T-Head TH1520 boot firmware

The TH1520 workflow builds these board and RAM profiles from a pinned commit on the Zhihe U-Boot 2024.10 branch. Pushes that change the workflow or files in `zhihe/a200/` upload the board archives to GitHub Actions. Successful runs on `master` also publish them under the `release-th1520` tag. [Workflow](../../.github/workflows/th1520.yml)

| Board and RAM | Archive | Persistent firmware image |
| --- | --- | --- |
| Lichee Pi 4A, 8 GiB | `bl-lpi-4a-8g.zip` | `binman-emmc_boot-loader.img` for eMMC BOOT0 |
| BeagleV Ahead, 4 GiB | `bl-beaglev-ahead-4g.zip` | `binman-emmc_boot-loader.img` for eMMC BOOT0 |
| Milk-V Meles, 4 GiB | `bl-milkv-meles-4g.zip` | `binman-spi-nor-loader.img` for onboard NOR |
| Milk-V Meles, 8 GiB | `bl-milkv-meles-8g.zip` | `binman-spi-nor-loader.img` for onboard NOR |
| Milk-V Meles, 16 GiB | `bl-milkv-meles-16g.zip` | `binman-spi-nor-loader.img` for onboard NOR |

Each archive contains `binman-spl-with-fit-rvbl.bin` for USB RAM recovery and the persistent firmware image listed above. Choose the archive for your exact board and RAM size and extract it before flashing.

To boot U-Boot into RAM, put the board into BootROM USB mode and run:

```sh
fastboot flash ram binman-spl-with-fit-rvbl.bin
fastboot reboot
```

U-Boot enters USB Fastboot after a three-second countdown. Once the U-Boot Fastboot device appears, run the command for your board to write the persistent boot firmware.

For eMMC BOOT0 on Lichee Pi 4A and BeagleV Ahead, run

```sh
fastboot flash mmc0boot0 binman-emmc_boot-loader.img
```

For onboard NOR on Milk-V Meles, run

```sh
fastboot flash nor0-firmware binman-spi-nor-loader.img
```

Physical Meles NOR cold boot remains unverified. The OS disk supplies the operating system, Linux DTB and extlinux configuration.

The workflow builds the pinned Zhihe OpenSBI revision with the generic platform and a link address of zero. It verifies the SHA-256 of the checked-in AON firmware before packaging. The blob comes from `rootfs/boot/light_aon_fpga.bin` in the Zhihe A200 SDK archive `zhihesdk-develop-a200_evb.tar.gz`. [AON firmware](blobs/light_aon_fpga.bin)
