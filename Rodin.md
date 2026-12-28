# Fenrir – Rodin (POCO X7 Pro / Redmi Turbo 4) Guide

This guide combines and updates the patch-maintenance docs from [`DynamisOp/fenrir`](https://github.com/DynamisOp/fenrir) (with fixes to two ARM64 offset notes) for this `xyzuniverse/fenrir`-based fork, which preserves **separate versioned targets**:

- `rodin` → HyperOS 3 (`bin/rodin.bin`, `OS3.0.300.0.WOJEUXM`)
- `rodin-os4` → HyperOS 4 CN (`bin/rodin-os4.bin`, `OS4.0.3.0.XOJCNXM`)
- `rodin-os402-in` → HyperOS 4 India (`bin/rodin-os402-in.bin`, `OS4.0.2.0.XOJINXM`, only `bypass_lock_control` differs due to a `-0x17` string-table shift: `00 f8 3b 91` → `00 9c 3b 91`)

> **CRITICAL SAFETY WARNING**
> Fenrir is **not** a bootloader-unlock exploit. It **only works when the bootloader is already unlocked** (`seccfg = unlocked`), where MediaTek's Preloader skips verifying `bl2_ext`. Flashing a fenrir-patched `lk` onto a **locked** bootloader will **hard-brick** the device.

---

## 1. `lk.img` vs. `.bin` (Are They Different?)

**No — they are the exact same raw bootloader partition image.**

- Fastboot / stock ROM packages usually name it `lk.img`.
- Fenrir's repo and scripts conventionally name it `bin/<device>.bin` and output `<device>-fenrir.bin`.
- Neither format has an extra wrapper (unlike Android sparse `system.img`). The file extension does **not** matter to `fastboot flash` — you can flash either `.bin` or `.img` directly to the active `lk` slot (`lk_a` or `lk_b`).

---

## 2. Building with GitHub Actions (Recommended)

Go to **Actions → Build Fenrir LK → Run workflow**:

1. **device:** Pick `rodin-os4` (HyperOS 4), `rodin` (HyperOS 3), or enter a custom target in `custom_device` (e.g., after adding `rodin-os402-in` in `injector/devices.py`).
2. **bootloader_path / bootloader_url:**
   - Leave both blank to use `bin/<device>.bin` from this repo.
   - Set `bootloader_path` to another file in the repo (e.g., `bin/lk-402-in.img`).
   - Or paste a direct download link in `bootloader_url` (e.g., a private release asset) so you don't have to commit stock binaries to git history.
3. **output_ext:** Choose `img` (default) or `bin`.
4. **build_payload:** Leave `false` for `rodin` / `rodin-os4` (neither has a C payload header in `payload/devices/`, so skipping the ARM GCC toolchain download makes builds finish in ~20 seconds).
5. **strict_patches:** Keep `true` (default). The workflow **fails instead of uploading an artifact** if any patch prints `Warning: Pattern not found` or if `lk` / `bl2_ext` is not re-signed.

Download the resulting artifact zip — it contains the patched image, its `.sha256` checksum, and `build.log`.

---

## 3. Summary of `rodin-os4` Patches (HyperOS 4.0.3 Baseline)

| Patch Name | Target(s) | Purpose |
|---|---|---|
| `sec_get_vfy_policy` | `lk`, `bl2_ext`, `aee` | Disable signature verification policy (always return `0`) |
| `bypass_security_control` | `lk`, `aee` | Skip security error check so fastboot commands always run |
| `spoof_sboot_state` | `lk`, `bl2_ext`, `aee` | Report secure boot state as enabled (production chip) |
| `spoof_lock_state` | `lk` | Report bootloader state as `LKS_LOCK` to Android/TEE |
| `bypass_lock_control` | `lk` | Allow `fastboot flash` even while lock state is spoofed locked |
| `bypass_cmd_erase_lock_control` | `lk`, `aee` | Allow `fastboot erase` even while lock state is spoofed locked |
| `avb_allow_verification_error` | `lk` | Allow modified images to boot despite AVB verification mismatch |
| `force_green_state` | `lk` | Force Verified Boot state to Green (`0`) instead of Orange/Red |
| `bypass_imgkey_region_check` | `lk` | Skip image-key region check (cross-region / CN ↔ Global/IN boot) |
| `bypass_sku_check` | `lk` | Skip AVB SKU check (`bypass_check_imgkey`) |

When Xiaomi compiles a new HyperOS release, **6 of the 10 patches usually keep matching**, while **4 patches** commonly shift bytes and trigger warnings:

```text
Warning: Pattern not found for patch 'bypass_lock_control'
Warning: Pattern not found for patch 'force_green_state'
Warning: Pattern not found for patch 'bypass_imgkey_region_check'
Warning: Pattern not found for patch 'bypass_sku_check'
```

| Patch Name | Current `rodin-os4` Pattern (Hex) | Current Replacement (Hex) |
|---|---|---|
| `bypass_lock_control` | `00 f8 3b 91 c3 00 00 14 e8 0f 40 b9 1f 05 00 71 21 01 00 54` | `00 f8 3b 91 c3 00 00 14 e8 0f 40 b9 1f 05 00 71 09 00 00 14` |
| `force_green_state` | `e8 04 00 f0 00 c1 01 b9 bf 23 03 d5` | `e8 04 00 f0 1f c1 01 b9 bf 23 03 d5` |
| `bypass_imgkey_region_check` | `fe 0a 01 94 00 05 00 34` | `fe 0a 01 94 28 00 00 14` |
| `bypass_sku_check` | `f6 03 00 aa 4f f0 fe 97 e0 00 00 34` | `f6 03 00 aa 4f f0 fe 97 7c 00 00 14` |

---

## 4. How to Update the 4 Fragile Patterns on New Firmware

### A. `bypass_lock_control`
- **Purpose:** Fastboot flashing checks if device lock state equals `1` (`cmp w8, #1`). If locked, it prints `"Flashing is not allowed in Lock state"`; otherwise `b.ne +0x24` skips the error.
- **Mechanism:** Replaces `b.ne +0x24` (`21 01 00 54`) with unconditional `b +0x24` (`09 00 00 14`).
- **How to find:**
  1. Search `lk` for `e8 0f 40 b9 1f 05 00 71` (`ldr w8, [sp, #12] ; cmp w8, #1`).
  2. Pick the hit immediately before `"Flashing is not allowed in Lock state"` with `b.ne +0x24` (`21 01 00 54`).
  3. Include the 2 preceding instructions (total 20 bytes) and change the last 4 bytes to `09 00 00 14`.

### B. `force_green_state`
- **Purpose:** Forces Verified Boot state to Green (`0`) instead of Orange (`1`) / Red (`2`).
- **Mechanism:** `set_boot_state()` executes `adrp x8, <page> ; str w0, [x8, #448] ; autiasp ; ret`. Changes `str w0` (`00 c1 01 b9`) to `str wzr` (`1f c1 01 b9`).
- **How to find:**
  1. Search `lk` for `00 c1 01 b9 bf 23 03 d5` (`str w0, [x8, #448] ; autiasp`).
  2. Capture the preceding 4-byte `adrp x8` instruction (changes by page offset, e.g., `e8 04 00 d0` on OS3 vs `e8 04 00 f0` on OS4.0.3).
  3. Pattern: `<adrp_bytes> 00 c1 01 b9 bf 23 03 d5` → Replacement: `<adrp_bytes> 1f c1 01 b9 bf 23 03 d5`.

### C. `bypass_imgkey_region_check`
- **Purpose:** Skips the image-key region check so cross-region firmware boots cleanly.
- **Mechanism:** Calls `strcmp(region, "yes")` followed by `cbz w0, +0xa0` (`00 05 00 34`). Patch replaces it with unconditional `b +0xa0` (`28 00 00 14`) to jump straight to `"lk bypass check region img key\n"`.
- **How to find:**
  1. Find string `"lk bypass check region img key"` in `lk`.
  2. Inspect its xref: locate `bl <strcmp>` followed by `cbz w0, +0xa0` (`00 05 00 34`).
  3. Pattern: `<bl_strcmp_bytes> 00 05 00 34` → Replacement: `<bl_strcmp_bytes> 28 00 00 14`.

### D. `bypass_sku_check`
- **Purpose:** Bypasses the AVB SKU verification check on POCO X7 Pro / Redmi Turbo 4.
- **Mechanism:** Reads `bypass_check_imgkey`, runs `bl <strlen>`, then `cbz w0, +0x1c` (`e0 00 00 34`) to fall through to the strict check. Patch replaces `cbz` with unconditional `b +0x1f0` (`7c 00 00 14`) to jump directly to `[AVB] bypass check region img key\n`.
- **How to find:**
  1. Find string `bypass_check_imgkey` in `lk`.
  2. Inspect its xref: locate `mov x22, x0 ; bl <strlen> ; cbz w0, <fallback>` (`f6 03 00 aa <bl_strlen_bytes> e0 00 00 34`).
  3. Replace the last 4 bytes with `7c 00 00 14` (double-check the branch target distance in disassembly if the function layout changed).

---

## 5. Local Build & Safe Flashing

1. **Install dependency (no ARM GCC needed for `rodin` / `rodin-os4`):**
   ```bash
   pip install -r requirements.txt
   ```
2. **Patch directly (fast, patch-only):**
   ```bash
   ./inject.sh rodin-os4 /path/to/stock_lk.img -o rodin-os4-fenrir.img
   ```
   Verify **every** patch reports `Successfully applied patch ...` with **zero** `Warning: Pattern not found` lines, and that `lk`, `bl2_ext`, and `aee` are all re-signed.
3. **Keep untouched stock backups & flash both slots with the ENG Preloader (unlocked BL only):**
   ```bash
   fastboot flash lk_ab rodin-os402-in-fenrir.img
   fastboot flash preloader_ab preloader_rodin.bin
   ```
   - **Format Data after flashing** (back up personal files first) so `/data` encryption keys and TEE/Keystore state are recreated under the new Fenrir Green/locked boot state.
   - **Disable MTE (Memory Tagging Extension)** in your ROM/device setup to counter the known side effect of the `MT6899` ENG Preloader.
   - *(If something fails to boot, re-flash your untouched stock `lk.img` and stock preloader in fastboot.)*

---

## Credits

- Original exploit & `liblk`: [`R0rt1z2/fenrir`](https://github.com/R0rt1z2/fenrir)
- Original `rodin` & `rodin-os4` patches + cross-region bypass: [`xyzuniverse/fenrir`](https://github.com/xyzuniverse/fenrir) (Ido)
- `Rodin.md` guide baseline: [`DynamisOp/fenrir`](https://github.com/DynamisOp/fenrir) (DynamisOp & Omkar Parte)
