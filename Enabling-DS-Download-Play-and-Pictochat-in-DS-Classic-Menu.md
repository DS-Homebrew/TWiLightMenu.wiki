If you're using a DSi console, you should already be able to launch those apps.    
Otherwise, proceed below.

1. Find CIAs of DS Download Play and Pictochat.
2. Open a hex editor, and open the CIAs in the hex editor.
3. Select a block of 0x3900, starting at offset 0, then delete.     
Do this for both CIAs.
4. Make sure these are written at offset 0C in the first row:    
-Download Play: `HNDA`    
-Pictochat: `HNEA` (replacing `A3SS` or other different TID)     
Doing this will fix communication errors.
5. Save DLP as `dlplay.nds`, and Pictochat as `pictochat.nds`, both at `sd:/_nds/`.