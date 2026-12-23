# PS5 14.10 — Fixes Hub & Setup Guide

> **Русская инструкция:** [README.md](README.md)  
> **Troubleshooting:** [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

Collection of **PS5 FW 14.10** rebuilds and fixes (`ps5-payload-sdk v0.50`), tested live on retail PS5 **14.10** (`AniketosHEN` + `kstuff-ng 14.10` + `ShadowMount+` + `TLG's Jailbreak`).

> **Disclaimer:** Experimental software. Keep PSN blocked, disable auto-updates, back up saves, and keep the official `14.10` `PS5UPDATE.PUP` handy.

---

## Included Fixes

| Component | Release | What changed / role | Live-tested on 14.10 |
|---|---|---|---|
| **[kstuff-ng 14.10](https://github.com/nvzard/unofficial-kstuff-14.10-elf/releases/tag/v2026.12.22-8823d23)** | `v2026.12.22-8823d23` | Kernel patcher (`feat/14.00-no-tf`, `P2/P3`, `noxo=1`). Exact same file (`2 062 920` B, SHA-256 `5393f005…`) verified on our PS5. | Yes |
| **[ShadowMount+](https://github.com/drakmor/ShadowMountPlus/releases/tag/1.7beta13)** | `1.7beta13` | Auto-mounter for folders, `.exfat`, `.ufs`, `.pfs`, and `fakelib` overlays. `1.7beta13` adds retail `14.00–14.42` ShellCore offsets *(live-tested with `1.7beta12-10-gc6c6b2`)*. | Yes (`1.7beta12-10-gc6c6b2`) |
| **[Overdrive](https://github.com/Varringard/overdrive/releases/tag/v1.1.6)** | `v1.1.6` | Rebuilt with `ps5-payload-sdk v0.50` (older SDK `v0.42` builds kernel-panic on `14.10`). | Yes (`PPSA99058`, 60 fps, service & downloads work) |
| **[ampr-emu-ng](https://github.com/Varringard/ampr-emu-ng/releases/tag/v0.5.4-14.10)** | `v0.5.4-14.10` | Works around denied `sceKernelMprotect` (`0x8002000d EACCES`) by exporting all 17 APR symbols from `libSceAmpr.sprx`, redirecting imports via `patch_eboot_apr.py`, and shipping **`ampr-autopatch.elf`** (auto-patches folders **and `.exfat` images**). | Yes: `PPSA35399` (Castlevania, folder), `PPSA06981` (Naruto, `.exfat`), `.exfat` scan/cache loop in `ampr-autopatch.elf` |
| **[np-fake-signin](https://github.com/Varringard/np-fake-signin/releases/tag/v1.4-14.10)** | `v1.4-14.10` | Rebuilt with `ps5-payload-sdk v0.50`, fixing **`SIGILL`** crash on `14.10` (upstream `v1.4` used SDK `v0.43`). | Yes (`auth.dat`, `config.dat`, and `USER1` registry keys written cleanly; reboot required to apply) |

### Direct Release Assets

- **kstuff-ng `14.10` (upstream `nvzard`):** [`kstuff.elf`](https://github.com/nvzard/unofficial-kstuff-14.10-elf/releases/download/v2026.12.22-8823d23/kstuff.elf) (`2 062 920` B) · [`kstuff.elf.sha256`](https://github.com/nvzard/unofficial-kstuff-14.10-elf/releases/download/v2026.12.22-8823d23/kstuff.elf.sha256)
- **ShadowMount+ `1.7beta13` (upstream `drakmor`):** [`ShadowMountPlus_1.7beta13.zip`](https://github.com/drakmor/ShadowMountPlus/releases/download/1.7beta13/ShadowMountPlus_1.7beta13.zip) (`1 907 337` B)
- **Overdrive `v1.1.6`:** [`Overdrive.exfat`](https://github.com/Varringard/overdrive/releases/download/v1.1.6/Overdrive.exfat) (`223 346 688` B), [`update.zip`](https://github.com/Varringard/overdrive/releases/download/v1.1.6/update.zip) (`48 361 538` B)
- **ampr-emu-ng `v0.5.4-14.10`:** [`ampr-autopatch.elf`](https://github.com/Varringard/ampr-emu-ng/releases/download/v0.5.4-14.10/ampr-autopatch.elf) (`154 264` B), [`libSceAmpr.sprx`](https://github.com/Varringard/ampr-emu-ng/releases/download/v0.5.4-14.10/libSceAmpr.sprx) (`714 448` B), [`patch_eboot_apr.py`](https://github.com/Varringard/ampr-emu-ng/releases/download/v0.5.4-14.10/patch_eboot_apr.py) (`5 320` B), [`SHA256SUMS`](https://github.com/Varringard/ampr-emu-ng/releases/download/v0.5.4-14.10/SHA256SUMS)
- **np-fake-signin `v1.4-14.10`:** [`np-fake-signin-ps5.elf`](https://github.com/Varringard/np-fake-signin/releases/download/v1.4-14.10/np-fake-signin-ps5.elf) (`122 048` B), [`SHA256SUMS`](https://github.com/Varringard/np-fake-signin/releases/download/v1.4-14.10/SHA256SUMS)

---

## Do you need Kraken before TLG?

**No.** Both **TLG** and **Kraken** launch directly from the PS5 User's Guide WebKit entry point:

- **[PS5-TLG-Jailbreak](https://github.com/thelogicalgate/PS5-TLG-Jailbreak)** — **14.10 only**, runs from macOS / Linux / Windows (Docker Desktop or WSL2). Installs the offline **`TLG's Jailbreak` (`TLGJ14101`)** tile + `AniketosHEN` + `/data/homebrew/TLG-Tile/kstuff.elf`. After the first run, no PC is needed.
- **[PS5-Kraken-Jailbreak](https://github.com/MotoSquid/PS5-Kraken-Jailbreak)** — **14.00 and 14.10**, web launcher (Inkjet).

> [!CAUTION]
> **Do NOT use Kraken's experimental `kstuff-ng-14.00-notf-fpkgp2-p3.elf` (SHA-256 `86ef057d…`, `SYS_mprotect` patch) on PS5 14.10.**  
> Tested on retail `14.10` — it **hard-freezes the console**. Use the standard `kstuff.elf` (`mja00/kstuff-ng` `feat/14.00-no-tf`, e.g. `8823d23`, `2 062 920` B).

---

## Quick Setup (PS5 14.10)

1. **Install TLG:** run [PS5-TLG-Jailbreak](https://github.com/thelogicalgate/PS5-TLG-Jailbreak) once (`run_1410_hen.command` on macOS, `sudo python3 run_1410_hen.py` on Linux, or `python3 scripts/docker_run.py` with Docker Desktop on Windows). On future boots just tap the **`TLG's Jailbreak`** tile on the PS5.
2. **Avoid double-launching `kstuff` / `ShadowMount+`:**
   - Keep **`[kstuff] autoload=false`** and **`[shadowmount] autoload=false`** in `/data/AniketosHEN/config.ini`.
   - Put `shadowmountplus.elf`, `ps5upload.elf`, and `ampr-autopatch.elf` (each with a `<name>.elf.auto_start` file containing `1`) in `/data/AniketosHEN/payloads/`.
   - **Do NOT add `kstuff.elf` to `payloads/*.auto_start`** — TLG already launches `/data/homebrew/TLG-Tile/kstuff.elf`.
3. **Install `ampr-autopatch`:** copy `libSceAmpr.sprx` to `/data/ampr-autopatch/libSceAmpr.sprx` and `ampr-autopatch.elf` + `.auto_start` to `/data/AniketosHEN/payloads/`. It scans game folders and `.exfat` images every 15s (unpacked `AMPRIDX3` dumps only; skips packed `.pak`/zstd/lz4 dumps). Logs: `/data/ampr-autopatch/autopatch.log`.
4. **Install Overdrive `v1.1.6`:** place `Overdrive.exfat` in `/data/homebrew/` (delete any older SDK `v0.42` copy). Requires `elfldr` on port `9021`.
5. **Fix Remote Play / offline sign-in:** send `np-fake-signin-ps5.elf` to port `9021` (requires offline activation via `offact`), then reboot the PS5.

## Credits

- [thelogicalgate/PS5-TLG-Jailbreak](https://github.com/thelogicalgate/PS5-TLG-Jailbreak) · [MotoSquid/PS5-Kraken-Jailbreak](https://github.com/MotoSquid/PS5-Kraken-Jailbreak) · [drakmor/ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus) · [mja00/kstuff-ng](https://github.com/mja00/kstuff-ng) · [EchoStretch/kstuff-ng](https://github.com/EchoStretch/kstuff-ng) · [quer3q/ampr-emu-ng](https://github.com/quer3q/ampr-emu-ng) · [drakmor/ampr_emu](https://github.com/drakmor/ampr_emu) · [MyLuxy/overdrive](https://github.com/MyLuxy/overdrive) · [earthonion/np-fake-signin](https://git.etawen.dev/earthonion/np-fake-signin) · [ps5-payload-dev/sdk](https://github.com/ps5-payload-dev/sdk)
