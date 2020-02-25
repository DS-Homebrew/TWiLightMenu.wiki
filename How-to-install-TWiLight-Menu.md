**WARNING**    
When using this with SD cards that are 64GB or above, make sure `Save FAT table cache` is disabled. Your SD card may become corrupt, due to an issue with saved FAT tables by nds-bootstrap.    
If it's already turned off when corruption happened, then it's due to an issue with either libnds or libfat.

*NOTE for 3DS/2DS users:*    
If you are coming from TWLoader, uninstall all of the TWLoader applications using a CIA manager (for example, FBI)

## Installing (DSi users with Unlaunch and/or HiyaCFW)
1. In the 7z file, extract the `_nds` folder from both the 7z root and the `DSi&3DS - SD card users` folder, to the SD Card root. Merge folders, when asked to.
2. Extract the `boot.nds` file from the `DSi&3DS - SD card users` folder, to the SD Card root.
3. Extract what's in `DSi - CFW users/SDNAND root` to the root of your SD card.
4. (Unlaunch users without HiyaCFW) In Unlaunch menu, go to options, and set the `No button` option to `TWLMENUPP`.

## Installing (3DS/2DS, via Updater)
1. Install the updater [here](https://github.com/RocketRobz/TWiLightMenu-Updater/releases), or with [QR code](https://gbatemp.b-cdn.net/attachments/twlmupdater-qrcode-png.187568/).
2. Launch the updater.
3. Touch `Release` next to `TWL Menu++`. Extraction may take a while.
4. Do Step 3 again, but for `nds-bootstrap`.

## Installing (3DS, Manual method)
1. Delete the `_nds` folder from the root of your SD card, if it exists
2. Download the latest version of TWiLight Menu++ from [the releases page](https://github.com/DS-Homebrew/TWiLightMenu/releases).
3. Copy `_nds/` folder to SD root.
4. Copy the contents of `3DS - CFW users/` to anywhere on the SD card.
5. Copy `_nds/` in `DSi&3DS - SD card users/` to the SD root.
6. Copy `boot.nds` in `DSi&3DS - SD card users/` to the SD root.
7. On the 3DS/2DS console, install the two CIAs.