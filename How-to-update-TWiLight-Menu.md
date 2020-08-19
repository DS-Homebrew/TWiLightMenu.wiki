**NOTE:** Starting with v6.8.3, DS game saves are stored in a `saves` folder in the exact same location as the DS (`.nds`) ROMs.
Please move them to that folder before updating.

## Flashcard Update instructions
1. Download the latest version [here](https://github.com/DS-Homebrew/TWiLightMenu/releases).
2. In the .7z file, copy `_nds/` and `boot.nds` to the root of your SD.
3. If your flashcard can autoboot to TWLMenu++, extract what's in `Autoboot/(your flashcard)` to the root of the flashcard's microSD card.

## Moving from SRLoader or DSiMenu++ (DSi & 3DS)
1. Go in `sd:/_nds/`.
2. Rename `SRLoader` or `DSiMenuPlusPlus` to `TWiLightMenu`.
3. Delete `53524C41` (and `534C524E` or `534C5254`, if exists) at `sd:/title/00030015`.
4. Continue with your preferred instructions below.

## DSi Update instructions
1. Download the DSi version of [the latest TWiLight Menu++ release](https://github.com/DS-Homebrew/TWiLightMenu/releases).
1. Extract the contents of the .7z file.
1. Copy `_nds/` and `boot.nds` to the root of your SD.
1. (HiyaCFW users) Put the `title` folder in the SD Card root.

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
1. In the .7z file, copy `_nds/` and `boot.nds` to the root of your SD.
1. Copy the two CIAs to the root of your SD.
1. Go into `System Settings` -> `Data Management` -> `DSiWare`, and delete TWiLight Menu++.
1. Use FBI to delete the remaining TWiLight Menu++ title.
1. Install the two CIAs.