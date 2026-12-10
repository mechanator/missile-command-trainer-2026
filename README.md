# missile-command-trainer-2026
Missile Command 2026 Trainer v1.1 (Atari 8-Bit &amp; 5200)
# Missile Command 2026 Trainer (Atari 8-Bit & Atari 5200)

A 2026 trainer release of Atari's classic **Missile Command (CXL4012)** for **Atari 8-bit home computers (400/800/XL/XE)** and the **Atari 5200 SuperSystem**, tested and ready for **Altirra64**.

## Trainer Features
* **Unlimited Missiles:** Fire unlimited anti-ballistic missiles (ABMs) as long as at least **1 of your 3 missile bases** remains intact.
* **Dual-Platform Support:** Builds both an Atari 8-bit executable (`missile.com`) and a raw Atari 5200 / cartridge binary (`missile.bin`).
* Modify build switch in the source code then make a .bin compiled for a 16K ROM image for the Atari 5200.

## Additional keys:
- press 0 to 9 for starting level
- press S for "smart mode"
- press J to control left base
- press K to control middle base
- press L to control right base
- press CONTROL-T to play in track-ball mode
- press SPACE BAR to pause game.

## Repository Contents
* `src/` — 6502 assembly source code (`missilec.asm`)
* `build/` — Pre-assembled `missile.bin` (and `missile.com` when built)
* `scripts/` — Windows batch build scripts (`make_bin.bat` for Atari 8-bit `.com`, `make_com.bat` for raw `.bin` cartridge image)
* `tools/` — ATasm 6502 cross-assembler (`atasm.exe`) for Microsoft Windows.
* `art/` — Scanned Atari 400/800 instruction manual cover (Model CXL4012) and vintage Atari software catalog pages
* `media/` — Era-authentic 1980s Atari TV commercials featuring *Missile Command* on the Atari 400 and Atari XEGS

## Running in Altirra64
1. **Atari 8-Bit Mode:**
   * Set **System → Configure System → Hardware** to **Atari 800 / 800XL / 130XE**.
   * Use **File → Boot Image...** and select `build/missile.com` (or attach `build/missile.bin` as a standard 16K cartridge).
2. **Atari 5200 Mode:**
   * Set **System → Configure System → Hardware** to **Atari 5200**.
   * Use **File → Attach Cartridge...**, select `build/missile.bin`, and choose an **16K 5200 cartridge** mapper if prompted.

## Building from Source
Run the included batch scripts from Windows Command Prompt using **ATasm**:
* **Atari 8-Bit Executable (`.com`):** `make_com.bat`
* **Raw ROM Cartridge Binary (`.bin`):** `make_bin.bat`

## Credits
Original "Missile Command +" by Paul Lee 2004, Homebrew
Fixed source code label and added unlimited missiles by mechanator aka dev_nullish aka argonator(Quakeworld)
* Original Game: Atari, Inc. (1980 / 1981, Model CXL4012)
* 2026 Trainer Hack & Homebrew Assembly Modifications: `dev_nullish`
