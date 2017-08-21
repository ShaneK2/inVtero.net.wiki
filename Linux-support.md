# ALL symbols from Microsoft symbol server are available.

## minimal DIA2 support + network service for pdb data
### CORECLR version almost completed 


## Struct data "dt nt!_EPROCESS"

https://pdb2json.azurewebsites.net/api/typedef/_EPROCESS?guid={dda812f4-ac28-4269-ab80-73d8423801a4}&age=1&timedate=0x595f24eb&vsize=0x889000&PDB=ntkrnlmp.pdb

## Find symbols loaded "X nt!*"

https://pdb2json.azurewebsites.net/api/SymFromName/x?symname=Ki*&name=ntoskrnl.exe&guid={dda812f4-ac28-4269-ab80-73d8423801a4}&age=1&PDB=ntkrnlmp.pdb&baseva=0xfffff80095e04000

## Find symbols by address "dds 0x123"

https://pdb2json.azurewebsites.net/api/SymFromAddr/x?symaddr=18446735280136572000&guid={dda812f4-ac28-4269-ab80-73d8423801a4}&age=1&PDB=ntkrnlmp.pdb&baseva=0xfffff80095e04000

## This one is special, .relocation data used for relocating and creating 1:1 mapping for disk PE from a memory version

https://pdb2json.azurewebsites.net/api/Relocs/x?name=ntoskrnl.exe&guid={dda812f4-ac28-4269-ab80-73d8423801a4}&age=1&timedate=0x595f24eb&vsize=0x889000&PDB=ntkrnlmp.pdb


# DIA interfaces to come soon.


