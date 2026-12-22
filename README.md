# SHRP Reborn for Galaxy M52 5G (m52xq) — GitHub Actions build package

Self-contained package to build SHRP Reborn recovery for the Samsung Galaxy
M52 5G (SM-M526B, codename `m52xq`) with working touch. No forking needed —
upload these files to a brand-new repo you create yourself.

## What's inside

- `.github/workflows/build.yml` — the build workflow
- `device/samsung/m52xq/` — device tree adapted for SHRP Reborn, with:
  - `shrp_m52xq.mk` product (inherits `vendor/shrp/config/common.mk`)
  - SHRP flags in `BoardConfig.mk`
  - LineageOS kernel (5.4.302), DTB and DTBO in `prebuilt/`
  - Matching Samsung/Synaptics touch modules in
    `recovery/root/lib/modules/` (vermagic `5.4.302-qgki-g9f7591664c86`)

The stock SHRP build ships an old 5.4.147 kernel whose touch modules don't
match the current vendor_boot, so touch is dead. This package uses the
kernel + touch modules from the working LineageOS recovery instead.

## Build it (manual steps)

> ⚠️ If your GitHub account is flagged/restricted, Actions may be disabled
> or workflows may not run. If that happens, appeal the flag or use an
> unrestricted account. Creating a new repo and uploading files usually
> still works even when forking doesn't.

1. Create a **new public repository** on GitHub (any name, e.g.
   `shrp-m52xq-build`). Do not initialise it with a README.
2. Upload the **contents** of this package (the `.github` folder, the
   `device` folder, and this README) to the repo root:
   - Web UI: "uploading an existing file" → drag the folders in → commit.
     Note: the web uploader can struggle with the 48 MB kernel file and
     hidden `.github` folder. If it fails, use git instead:
   - Git:
     ```bash
     git init
     git add -A
     git commit -m "SHRP m52xq build package"
     git branch -M main
     git remote add origin https://github.com/<you>/<repo>.git
     git push -u origin main
     ```
3. Open the repo's **Actions** tab. If prompted, click
   "I understand my workflows, enable them".
4. Select **Build SHRP m52xq** → **Run workflow** → Run.
5. Wait for the build (sync + compile can take 1–3 hours; the job times
   out at 6 hours). Watch the log if a step fails — disk space and the
   `vendor/shrp` check fail early with clear messages.
6. When it succeeds, download the **SHRP-m52xq-recovery** artifact from
   the workflow run page. It contains:
   - `SHRP-m52xq-recovery.img`
   - `SHRP-m52xq-odin.tar` (for Odin)
   - `sha256sums.txt`

## Flash it

Your phone only boots into the broken SHRP and has no working touch, so use
Samsung Download Mode with Odin on a PC:

1. Power off, then hold **Volume Up + Volume Down** and plug in the USB
   cable to enter Download Mode. Press Volume Up to confirm.
2. In Odin, load `SHRP-m52xq-odin.tar` in the **AP** slot and flash.
   (Untick Auto Reboot if you want to boot recovery manually with
   Volume Up + Power straight after flashing.)
3. Boot into recovery and test touch.

## Rollback

If anything goes wrong, flash the original working LineageOS recovery the
same way (Odin AP slot, Download Mode). Keep that image safe — do not
delete it.

## Notes / risks

- This package has **not** been tested on GitHub or on a device. The
  first workflow run may need small fixes (check the failing step's log).
- GitHub's free runners have limited disk; the workflow aggressively
  deletes preinstalled toolchains and adds 16 GB swap to fit the
  ~30 GB SHRP source plus build output.
- The recovery image must fit the 81,788,928-byte recovery partition;
  the workflow checks this before uploading.
- Flashing a custom recovery is at your own risk. Bootloader must be
  unlocked; vbmeta verification must already be disabled as with your
  current setup.
