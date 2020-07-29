**NOTE:** Starting with v6.8.3, DS game saves are stored in a `saves` folder in the exact same location as the DS (`.nds`) ROMs.
Please move them to that folder before updating.

## Moving from SRLoader or DSiMenu++
1. Go in `sd:/_nds/`.
2. Rename `SRLoader` or `DSiMenuPlusPlus` to `TWiLightMenu`.
3. Delete `53524C41` (and `534C524E` or `534C5254`, if exists) at `sd:/title/00030015`.
4. Continue with your preferred instructions below.

## DSi CFW Update instructions
1. Download the latest version [here](https://github.com/DS-Homebrew/TWiLightMenu/releases).
2. In the .7z file, copy `_nds/`, the folders in `DSi - CFW users/SDNAND root/`, and `DSi&3DS - SD card users/_nds/` to the root of your SD, as well as `DSi&3DS - SD card users/boot.nds`.
   - When copying from `DSi - CFW users/SDNAND root/` click `Replace` on Windows (if asked). On macOS click `Merge`. (if `Merge` is not a choice, hold alt/option when dragging the folder.)

## 3DS CFW Update instructions (via Updater)
1. Install the updater [here](https://github.com/RocketRobz/TWiLightMenu-Updater/releases) (or with [QR code](https://gbatemp.b-cdn.net/attachments/twlmupdater-qrcode-png.187568/)), if it's not already installed yet.
2. Launch the updater.
3. Touch Release next to TWL Menu++. Extraction may take a while.
4. Do Step 3 again, but for nds-bootstrap.

## 3DS CFW Update instructions (via Universal-Updater)
1. Setup [Universal-Updater](https://github.com/Universal-Team/Universal-Updater/releases) for your system (via either installing the 3dsx or cia).
2. Download the `NTR/TWL` Script. Do so via following the on screen prompts.
3. Go into the list of scripts, select the script you just downloaded and select what you'd like to update.

## 3DS CFW Update instructions (Manual method)
1. Download the latest version [here](https://github.com/DS-Homebrew/TWiLightMenu/releases).
2. Copy `_nds/` and `DSi&3DS - SD card users/_nds/` to the root of your SD, overwriting/merging the `_nds` folder there.
3. Copy `DSi&3DS - SD card users/boot.nds` to the root of your SD, overwriting the existing file.
4. Copy what's in `3DS - CFW users` to the root of your SD.
5. Delete TWiLight Menu++ from DSiWare Data Management in System Settings. (Skip, if your console is an iQue.)
6. Install the two CIAs.

## DSiWarehax/Unlaunch Update instructions
1. Download the latest version [here](https://github.com/DS-Homebrew/TWiLightMenu/releases).
2. In the .7z file, copy `_nds/`, `DSi&3DS - SD card users/_nds/`, and `DSi&3DS - SD card users/boot.nds` to the root of your SD.

## Flashcard Update instructions
1. Download the latest version [here](https://github.com/DS-Homebrew/TWiLightMenu/releases).
2. In the .7z file, copy `_nds/`, `Flashcard users/_nds/`, and `Flashcard users/boot.nds` to the root of your SD.
3. If your flashcard can autoboot to TWLMenu++, extract what's in `Flashcard users/Autoboot/(your flashcard)` to the root of the flashcard's microSD card.
