# FurnacetoSNES
RF5C68 VGM  for the SNES

To use it, activate Furnace Tracker and select the "Ricoh RF5C68" chip, with the frequency set to 12.5 MHz. 

Then, in "Song Speed," the "Base Tempo" should be set to 75. 

You then save as a VGM file. 

The "retrovgm" tool takes a VGM file as input and outputs a ".vgmx" file. 
The "vmxcopy" executable allows you to copy the "SAMPLE_PACK.brr" and your .vgmx file into demo.smc, an SNES ROM. 