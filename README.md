# HWP240yes

A temporary root tool for the HONOR tablet **HES-W00 (MagicOS 11)**. Root is valid only for the current boot; run this tool again after every reboot.

## Download

The APK is not uploaded to this repository.

## Supported versions

| System version | Available root methods |
| --- | --- |
| MagicOS 11.0.0.112 | 99491 |
| MagicOS 11.0.0.117 | 99491 |
| MagicOS 11.0.0.125 (latest) | 99490 / 143466 / 99233 / 99235 / 143204 / 99491 |

Default is 99233. With 99491, Bluetooth may drop briefly and recovers after a reboot.

## Prerequisites

- Install [Shizuku](https://shizuku.rikka.app/download/) and authorize this app (start the service via wireless debugging)
- Install a KernelSU manager: choose one of the official edition / KernelSU-Next / SukiSU Nova

## Credits

- **@hawyn** — origin of the 99491 root chain and the kit components (exp / su / ko_patch)
- **@青木信史 (HyperBreak)** — origin of the 99233 / 99235 / 99490 root chains; only device/version adaptation was done here
- **@v4bel / UAR** — discovery and public disclosure of CVE-2026-143204 and CVE-2026-143466: https://github.com/V4bel/UAR
- **xplicit-dev / RebirthRoot** — CVE-2026-143204 Android exploitation reference: https://github.com/xplicit-dev/RebirthRoot
- **feiguang-ai** — fgroot symbol extraction tool; the per-kernel symbol tables are generated from it
- **Researchers behind 99491** — discovery and public disclosure of the vulnerability
- **[KernelSU](https://github.com/tiann/KernelSU)** / **[Shizuku](https://github.com/RikkaApps/Shizuku)** / **[Stellar](https://github.com/roro2239/Stellar)** — kernel module, shell channel and auto-start on boot; the landscape side rail also follows KernelSU's UI
- **ONextBox** — UI reference for the portrait bottom capsule bar

## Disclaimer

- A personal hobby project, adapted only for the Win Pad (HES-W00). For other devices, please look for suitable software on your own.
- Does not modify partitions and does not unlock the bootloader.
- Update requests will be ignored.

For research and learning purposes on your own device only. Please comply with local laws and regulations.
