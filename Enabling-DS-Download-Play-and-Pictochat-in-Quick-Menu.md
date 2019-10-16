1. Find CIAs of DS Download Play and Pictochat around the internet, and download them.
2. Open a hex editor, and open the CIAs in the hex editor.
3. Trim the first 0x3900 bytes off the CIAs.
4. Make sure these are written at offset C:    
-Download Play: `HNDA`    
-Pictochat: `HNEA`
5. Save DLP as `dlplay.nds`, and Pictochat as `pictochat.nds`, both at `sd:/_nds/`.