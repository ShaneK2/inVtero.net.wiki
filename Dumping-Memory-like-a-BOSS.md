# Volatile memory forensic investigation 
A complicated and tedious process that currently involves significant manual tasking and far too often, major assumptions.  It often amazes me that when one of the most beneficial tactics of an attacker is misdirection, that we accept massive known vulnerabilities in accepted best practices.   

## These are not the bytes you are looking for...
Secure hash verification is the hallmark of file based integrity validation and attestation (known what your looking at is really what you think it is.).  Major companies are build on the premise of this, perhaps the original tripwire is famously known even today as a considerably powerful defense when used comprehensively.  Times changed and as it stands, in-memory-only attacks are here to stay.  There will be not tripwire event or alert to help isolate what's going on during a compromise.

A secondary aspect of the in-memory attack is that (at least on Windows) it is typical for a binary to be modified by the PE loader between disk and it's in-memory representation.  This was originally done to benefit run-time performance over load time, these modifications were a sort of glue to make references more efficient known as "Relocations".  Due to the historical nature of when relocations were devised, they were determined not to be needed after loading (correctly so) and a waste of memory so, they are unloaded immediately after any binary loads.  This makes things a real pain to then figure out if a given memory block originated from your disk or if it's the result of a compromise.  So much so that I believe it's an intractable problem that if you think you have a solution, you're probably wrong.

### Straddling
No not Texas Hold’em straddling, even though the effect of page straddling instructions raises the steaks against our efforts.
Some pages may be out of memory, which will (almost without exception) result in an instruction which straddles two pages to be the target of a relocation.  

