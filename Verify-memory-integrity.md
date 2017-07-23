# It only takes a minute at MOST!
Verify with bitmaps is very fast. Below we scanned Windows 10x64 to the tune of almost 8MILLION individual hash checks in just over 1 minute.

(example below 7941024 total hash checks, 7940942 were verified as secure 99.999%)

After you have run through DBLoad.py. You are ready to verify any system running the software you have compiled into you're database.

# VadVerifyDump.py (point it at your .vmem, xen (xl dump) or pagedump(blue screen))  I'll support more formats over time but you can also convert images with other tools.

Below is the output from a real verification. I have some more time to put into reversing kernel changes to it's running image, however due to the use of 2MB large pages.  The kernel data section's are mapped as executable and prevent us from safely ignoring them, this is the basis for the majority of "failed" integrity checks.

```sh
Process PID [      1412] CR3 [    00002AB0B000] Path [\Device\HarddiskVolume3\Windows\System32\spoolsv.exe] Validated to 100.000
Process PID [      3136] CR3 [    00011AC28000] Path [\Device\HarddiskVolume3\Windows\SystemApps\ShellExperienceHost_cw5n1h2txyewy\ShellExperienceHost.exe] Validated to 100.000
Process PID [      2340] CR3 [    000025B8E000] Path [\Device\HarddiskVolume3\Windows\System32\svchost.exe] Validated to 100.000
Process PID [      2560] CR3 [    000103F52000] Path [\Device\HarddiskVolume3\Windows\ImmersiveControlPanel\SystemSettings.exe] Validated to 100.000
Process PID [      1996] CR3 [    000117478000] Path [\Device\HarddiskVolume3\Program Files\VMware\VMware Tools\vmtoolsd.exe] Validated to 100.000
Process PID [      4484] CR3 [    0000118C4000] Path [\Device\HarddiskVolume3\Windows\System32\vmcompute.exe] Validated to 100.000
Process PID [       384] CR3 [    0000329BC000] Path [\Device\HarddiskVolume3\Windows\System32\svchost.exe] Validated to 100.000
Process PID [      5800] CR3 [    0000186E4000] Path [\Device\HarddiskVolume3\Windows\System32\dllhost.exe] Validated to 100.000
Process PID [      2380] CR3 [    0000252C6000] Path [\Device\HarddiskVolume3\Program Files\VMware\VMware Tools\VMware VGAuth\VGAuthService.exe] Validated to 100.000
Process PID [      3300] CR3 [    000006928000] Path [\Device\HarddiskVolume3\Windows\System32\SearchIndexer.exe] Validated to 100.000
Process PID [       516] CR3 [    000205A1D000] Path [\Device\HarddiskVolume3\Windows\System32\csrss.exe] Validated to 100.000
Process PID [       732] CR3 [    00003557E000] Path [\Device\HarddiskVolume3\Windows\System32\lsass.exe] Validated to 100.000
Process PID [      1072] CR3 [    000031DD1000] Path [\Device\HarddiskVolume3\Windows\System32\svchost.exe] Validated to 100.000
Process PID [      2256] CR3 [    000026833000] Path [\Device\HarddiskVolume3\Program Files\VMware\VMware Tools\vmtoolsd.exe] Validated to 100.000

Process PID [         4] CR3 [    0000001AB000] Path [                                            System] Validated to 99.993
Region:                                                          hal.dll.rdata  Addr:         F80102E5E000 Len:     C000 ( 755/ 756)       99.868
Failure address list; F80102E5EC00
Region:                                                           hal.dllGFIDS  Addr:         F80102E93000 Len:     1000 (  62/  63)       98.413
Failure address list;
Region:                                                           ACPI.sysPAGE  Addr:         F80D732D0000 Len:    25000 (2330/2331)       99.957
Failure address list;
Region:                                                      ntoskrnl.exe.text  Addr:         F8010260A000 Len:   235000 (35591/35595)       99.989
Failure address list;
Region:                                                   ntoskrnl.exeINITKDBG  Addr:         F8010283F000 Len:    12000 (1131/1134)       99.735
Failure address list; F80102845480 F80102848980 F8010284F100
Region:                                                     ntoskrnl.exe.rdata  Addr:         F80102854000 Len:    9F000 (10007/10017)       99.900
Failure address list; F80102898500 F801028AF300 F801028CF780 F801028EEE80
Region:                                                           ntoskrnl.exe  Addr:         F801028FB000 Len:    A2000 (10204/10206)       99.980
Failure address list; F80102940C00
Region:                                                     ntoskrnl.exe.pdata  Addr:         F80102958000 Len:    4F000 (4973/4977)       99.920
Failure address list; F80102967380 F80102995500
Region:                                                     ntoskrnl.exe.gfids  Addr:         F801029A7000 Len:     2000 ( 125/ 126)       99.206
Failure address list;
Region:                                                       ntoskrnl.exeINIT  Addr:         F80102D78000 Len:    6B000 (6733/6741)       99.881
Failure address list; F80102D80000 F80102D98580 F80102DBD600 F80102DC1580 F80102DC4B80
Region:                                                      ntoskrnl.exe.rsrc  Addr:         F80102DE3000 Len:    3A000 (3650/3654)       99.891
Failure address list; F80102DF8A80 F80102E15480
Process PID [      6244] CR3 [    000111DBC000] Path [\Device\HarddiskVolume3\Windows\System32\Taskmgr.exe] Validated to 100.000
7941024 total hash checks, 7940942 were verified as secure 99.999%
>>>
>>> print "Done! Total runtime: " + TotalRunTime.Elapsed.ToString()
Done! Total runtime: 00:01:09.6957097
`
