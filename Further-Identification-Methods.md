Some other methods that may be found useful.

## Second Content File Hash

Useful for cMIOS. Need to specify name of second content file, but allows first content file to freely vary, which is used by d2x cIOS for metadata tagging. Another advantage is the relevant hash can be read from the TMD and needn’t be computed. I’m undecided on if this should be used instead of content block hash. My thoughts are maybe specifying custom system titles using a dictionary mapping content ID to hash, which has to compare exactly to a reference dictionary, would be a general and flexible solution that still verifies integrity, in tandem with hash checks ES performs when installing titles.

Thanks to @XFlak for compiling these:

**cMIOSes:**

```
42d6aec1e5e5f8652f8fddd07b2ef92058648ff5 DIOS MIOS Lite v1.3
e6b5aefdaf7318c758d007450a6c1816ddb409c1 DIOS MIOS Lite v2.11
aff3d5d66882ef69a16bb980e8677b86b6382315 DIOS MIOS v2.11
776739976c879f3ed7544977e328d11e333adaec Waninkoko rev5 cMIOS[4]
ae2d5ede3459b61deb7a58072e354687d141b108 WiiGator GCBL v0.2 cMIOS[4]
e38ae1654cde5ee5e6b61f40a7374ff8314e352b WiiGator WiiPower v0.2 cMIOS[10]
77dd7139c399237426f80f66e3f855721a9a531b Swiss r1788 cMIOS[10]
```