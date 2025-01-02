Some other methods that may be found useful.

## Second Content File Hash

Useful for cMIOS. Need to specify name of second content file, but allows first content file to freely vary, which is used by d2x cIOS for metadata tagging. Another advantage is the relevant hash can be read from the TMD and needn’t be computed. I’m undecided on if this should be used instead of content block hash. My thoughts are maybe specifying custom system titles using a dictionary mapping content ID to hash, which has to compare exactly to a reference dictionary, would be a general and flexible solution that still verifies integrity, in tandem with hash checks ES performs when installing titles.

Thanks to @XFlak for compiling these:

**cMIOSes:**

```
3291990f6b462ad0762f4c7770ba6246 DIOS MIOS Lite v1.3 
aa7496f211663f10f98b01691816bc03 DIOS MIOS Lite v2.11 
a4e0f0e4dc2a29453e5f03428b38e308 DIOS MIOS v2.11 
74c689faf725bcf2e9d0bdda5936f7c8 Waninkoko rev5 cMIOS[4] 
817e84da97dd5f609ffa27ae2c81a3cc WiiGator GCBL v0.2 cMIOS[4] 
bd9e5202c308714d43e4ad47944bb431 WiiGator WiiPower v0.2 cMIOS[10] 
ce3c13bc6854d52a113d21bf43657efc Swiss r1788 cMIOS[10]
```