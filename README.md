# COS17 alioth — Kernel fix k26g

For the **ColorOS 17 port for POCO F3 / Redmi K40 / Mi 11X (alioth)**, RC Beta 2 and RC Beta 3.

**Fixes:** bootloop / reboot shortly after boot or at the setup screen ("Bonjour") **with a SIM and mobile data**.
Cause: kernel crash (CFI) in the mobile-data idle timer (`xt_HARDIDLETIMER`, read by `dpmd`). RC Beta 3 shipped
without this fix by mistake.

## Download
`COS17-alioth-KernelFix-k26g.zip` from **[Releases](../../releases/latest)** (72.5 MB)
sha256 `cb5393ada0eb65ff8b7b67d2eafbeb902cc55822d81f29c1f7e5200df29ebc37`

## Install (data is kept)
1. Copy the zip to the phone.
2. Reboot to OrangeFox (built into the ROM): power off, then **Volume Up + Power**.
3. Install the zip. It writes **only boot_a and boot_b**, checks every write, and stops without writing if the phone
   is not alioth or the ROM is not installed.
4. Reboot system.

New install of RC Beta 3: install the ROM with the PC script, then flash this zip in OrangeFox **before the first boot**.

The image is signed with the ROM's kernel-lock key, so the lock accepts it and **your data stays**. Do not flash any
other kernel or boot.img on this ROM.

## Details
- boot.img sha256 `89ab86fe812fd94387912728bb42f5150a26f3f3a0ecb0e92c3c1b3523c6b36e`, Linux 4.19.325 (k26g).
- Change vs k26f: `xt_HARDIDLETIMER` sysfs show uses the `device_attribute` signature (clang CFI).

## License
The kernel is GPL-2.0. Its complete corresponding source is available on request from the author (written offer,
valid 3 years from this release): open an issue in this repository.
