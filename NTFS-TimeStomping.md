## Timestomping

"A technique that modifies the timestamp.

### How?

This can be accomplished by making files appear to have been created outside the incident timeframe, often by years and could lead to important artifacts be outside of the scope


### Why

Timestomping can be used to blend within the available files found on a system


### Detection

Compare the timestamp differences in NTFS attributes (0x10 and 0x30) found within the $MFT

If the subseconds timestamp in the $MFT 0x10 attribute is .00000

If the 0x10 timestamp appears to occur before a 0x30 $MFT timestamp

If you find context inconsistency in the timestamp of a file relating to its name, parent folder and other details
* USNjrnl
* 


0x10 -

0x30 - file name attributes