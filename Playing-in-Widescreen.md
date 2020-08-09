Requires an Old/New Nintendo 3DS or 2DS console.

**Preparation**
* Make sure Luma's `boot.firm` is on the SD root for this to work.
* If you used TWiLight Menu++ Updater or Universal-Updater to update, please install the latest TWiLight Menu++ CIAs using FBI.

1. Download [TWPatch](https://puu.sh/G8sEO/87b4c649e3.cia) ([GBATemp thread](https://gbatemp.net/threads/twpatcher-ds-i-mode-screen-filters-and-patches.542694/)).
1. Install the CIA.
1. Launch TWPatch.
1. By default, the widescreen image will not be horizontally filtered.    To fix that, hold Y and press B, then select `GPU scale test`, and press B. (Ignore health hazard warning.)
1. Press X+START to generate a `TwlBg.cxi` file with widescreen.
1. When it's done, move `TwlBg.cxi` from `sd:/luma/sysmodules/` to `sd:/_nds/TWiLightMenu/TwlBg/`.    
(Create the `TwlBg` folder, if it doesn't exist.)
1. Rename `TwlBg.cxi` to `Widescreen.cxi`.
1. In Luma config, enable external FIRMs and modules.
1. Re-launch TWPatch.
1. Select a filter of your choice (or select `Nintendo default`), and press START.
1. In the TWiLight Menu++ settings, switch the page to `Games/Apps settings`, and set `Screen Aspect Ratio` to `16:10`.
- This can be done per-game as well.

You're all done! Enjoy your DS games in widescreen!    
**NOTE:**
When launching a game in widescreen, the horizontal pixels will not have a filter applied. This is normal (at least for now).    
Also, Do not hold `START` or `SELECT` when launching TWLMenu++, if you don't want widescreen to look glitched.

Not every game is widescreen compatible. [We have created a list of games with widescreen](https://github.com/DS-Homebrew/TWiLightMenu/blob/master/7zfile/3DS%20-%20CFW%20users/Games%20supported%20with%20widescreen.txt)