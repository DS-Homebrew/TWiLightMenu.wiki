Requires an Old/New Nintendo 3DS or 2DS console.

**Preparation**
* Make sure Luma's `boot.firm` is on the SD root for this to work.

1. Download and install [TWPatcher](https://gbatemp.net/threads/twpatcher-ds-i-mode-screen-filters-and-patches.542694/).
3. Launch TWPatch.
4. Press X+START to generate a `TwlBg.cxi` file with widescreen.
5. When it's done, move `TwlBg.cxi` from `sd:/luma/sysmodules/` to `sd:/_nds/TWiLightMenu/TwlBg/`.    
(Create the `TwlBg` folder, if it doesn't exist.)
6. Rename `TwlBg.cxi` to `Widescreen.cxi`.
7. In Luma config, enable external FIRMs and modules.
8. Re-launch TWPatch.
9. Select a filter of your choice (or select `Nintendo default`), and press START.
10. In the TWiLight Menu++ settings, switch the page to `Games/Apps settings`, and set `Screen Aspect Ratio` to `16:10`.
- This can be done per-game as well.

You're all done! Enjoy your DS games in widescreen!    
**NOTE:**
When launching a game in widescreen, the horizontal pixels will not have a filter applied. This is normal (at least for now).    
Also, Do not hold `START` or `SELECT` when launching TWLMenu++, if you don't want widescreen to look glitched.

Not every game is widescreen compatible. [We have created a list of games with widescreen](https://github.com/DS-Homebrew/TWiLightMenu/blob/master/7zfile/3DS%20-%20CFW%20users/Games%20supported%20with%20widescreen.txt)