# HWP240yes

A temporary root tool for the HONOR tablet **HES-W00 (MagicOS 11)**. Root is valid only for the current boot; run this tool again after every reboot.

## Download

Download the latest APK from [Releases](https://github.com/mingyu0401/HWP240yes/releases).

## Supported versions

| System version | Available root methods |
| --- | --- |
| MagicOS 11.0.0.112 | 99491 |
| MagicOS 11.0.0.117 | 99491 |
| MagicOS 11.0.0.125 (latest) | 99233 / 99235 / 99490 / 99491 |

Default is 99233. With 99491, Bluetooth may drop briefly and recovers after a reboot.

## Prerequisites

- Install [Shizuku](https://shizuku.rikka.app/download/) and authorize this app (start the service via wireless debugging)
- Install a KernelSU manager: choose one of the official edition / KernelSU-Next / SukiSU Nova

## Credits

- **@hawyn** — origin of the 99491 root chain and the kit components (exp / su / ko_patch)
- **@青木信史 (HyperBreak)** — 99491 profile data and methodology
- **feiguang-ai** — fgroot symbol extraction tool; the per-kernel symbol tables are generated from it
- **Researchers behind 99491** — discovery and public disclosure of the vulnerability
- **[KernelSU](https://github.com/tiann/KernelSU)** / **[Shizuku](https://github.com/RikkaApps/Shizuku)** / **[Stellar](https://github.com/roro2239/Stellar)** — kernel module, shell channel and auto-start on boot

## Disclaimer

- A personal hobby project, adapted only for the Win Pad (HES-W00). For other devices, please look for suitable software on your own.
- Does not modify partitions and does not unlock the bootloader.
- Update requests will be ignored.

For research and learning purposes on your own device only. Please comply with local laws and regulations.
