Requires an Old/New Nintendo 3DS or 2DS console, and a 64-bit Windows PC.

**Preparation**
* Make sure Luma's `boot.firm` is on the SD root for this to work.

1. Get TWPatch [here](https://gbatemp.net/threads/twpatcher-ds-i-mode-screen-filters-and-patches.542694/).
2. Install the CIA.
3. Launch the CIA.
4. Press X+START to generate a `TwlBg.cxi` file with widescreen.
5. When it's done, move `TwlBg.cxi` from `sd:/luma/sysmodules/` to `sd:/_nds/TWiLightMenu/TwlBg/`.
6. Rename `TwlBg.cxi` to `Widescreen.cxi`.
7. In Luma config, enable external FIRMs and modules.
8. In TWLMenu++ settings, switch the page to `Games/Apps settings`, and set `Screen Aspect Ratio` to `16:10`.
9. This can be done per-game as well.

You're all done! Enjoy your DS games in widescreen!    
**NOTE:**
When launching a game in widescreen, the horizontal pixels will not have a filter applied. This is normal (at least for now).    
Also, Do not hold `START` or `SELECT` when launching TWLMenu++, if you don't want widescreen to look glitched.