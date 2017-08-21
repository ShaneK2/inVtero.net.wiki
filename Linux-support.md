# ALL symbols from Microsoft symbol server are available.

## Use LLVM-TOOLS from command line to find parameters to query server

For any binary PE (DLL/EXE/SYS) LLVM has support to emit a (JSON) structure that has the required calling data.

### Example llvm-readobj-4.0 -coff-debug-directory ntoskrnl.exe
```
File: ntoskrnl.exe
Format: COFF-x86-64
Arch: x86_64
AddressSize: 64bit
DebugDirectory [
  DebugEntry {
    Characteristics: 0x0
    TimeDateStamp: 2017-07-07 06:06:35 (0x595F24EB)
    MajorVersion: 0x0
    MinorVersion: 0x0
    Type: CodeView (0x2)
    SizeOfData: 0x25
    AddressOfRawData: 0x2C29A0
    PointerToRawData: 0x2C03A0
    PDBInfo {
      PDBSignature: 0x53445352
      PDBGUID: (F4 12 A8 DD 28 AC 69 42 AB 80 73 D8 42 38 01 A4)
      PDBAge: 1
      PDBFileName: ntkrnlmp.pdb
    }
  }
```

## There are 2 set's of required parameters.  One for PDB's the other for the binary data (reloc) calls.

### Required Parameters found in CODEVIEW header (LLVM-TOOLS)
GUID = DebugDirectory.DebugEntry.PDBInfo.PDBGUID
AGE = DebugDirectory.DebugEntry.PDBInfo.PDBAge
PDB = DebugDirectory.DebugEntry.PDBInfo.PDBFileName

### GUID is in slightly wrong format from llvm-tools
I'll patch the server to allow for copy/paste from llvm's (backwards) output of GUID.

## Struct data "dt nt!_EPROCESS"

https://pdb2json.azurewebsites.net/api/typedef/_EPROCESS?guid={dda812f4-ac28-4269-ab80-73d8423801a4}&age=1&vsize=0x889000&PDB=ntkrnlmp.pdb

### Script to make dt calls (dt.sh) below

This script (dt.sh) will automate getting parameters and make web request.  

dt.sh [any.exe] [_SOME_TYPEDEF]

```bash
#/bin/bash
#
# ktwo@ktwo.ca
#
# Format a JSON web request for any binary
# PDBGUID: (F4 12 A8 DD 28 AC 69 42 AB 80 73 D8 42 38 01 A4)
# becomes {DDA812F4-AC28-4269-AB80-73D8423801A4}
#


JSON2PDB="https://pdb2json.azurewebsites.net/api/typedef/$2"
LLVMREADOBJ=llvm-readobj-4.0
CURL=curl

#yeah we call llvm 3 times oh well ;)
PDBFILENAME=`$LLVMREADOBJ --coff-debug-directory $1|grep PDBFileName|cut -f 2 -d :|tr -d " "`
PDBAGE=`$LLVMREADOBJ --coff-debug-directory $1|grep PDBAge|cut -f 2 -d :|tr -d " "`
PDBGUIDNFO=`$LLVMREADOBJ -coff-debug-directory $1|grep PDBGUID`
GUIDTRIM=`echo $PDBGUIDNFO|cut -d : -f 2|tr -d \( |tr -d \)`
GUIDLEN=`echo $GUIDTRIM|wc -w`

#these need to be reversed 
GUIDX=`(echo -n $GUIDTRIM|cut -d " " -f 4;echo -n $GUIDTRIM|cut -d " " -f 3;echo -n $GUIDTRIM|cut -d " " -f 2;echo -n $GUIDTRIM|cut -d " " -f 1)`
GUID1=`echo $GUIDX|tr -d " "|tr -d '\n'`

GUIDX=`echo -n $GUIDTRIM|cut -d " " -f 6;echo -n $GUIDTRIM|cut -d " " -f 5`
GUID2=`echo $GUIDX|tr -d " "|tr -d '\n'`

GUIDX=`echo -n $GUIDTRIM|cut -d " " -f 8;echo -n $GUIDTRIM|cut -d " " -f 7`
GUID3=`echo $GUIDX|tr -d " "|tr -d '\n'`

#not reversed
GUID4=`echo -n $GUIDTRIM|cut -d " " -f 9-10|tr -d " "`
GUID5=`echo -n $GUIDTRIM|cut -d " " -f 11-|tr -d " "`

FINALGUID="{$GUID1-$GUID2-$GUID3-$GUID4-$GUID5}"

echo "Parsed GUID = [$FINALGUID] PDBFileName = [$PDBFILENAME] PDBAGE = [$PDBAGE]"

echo "Contacting server with $CURL $JSON2PDB?guid=$FINALGUID&age=$PDBAGE&PDB=$PDBFILENAME"
$CURL "$JSON2PDB?guid=$FINALGUID&age=$PDBAGE&PDB=$PDBFILENAME"
```

## Find symbols loaded "X nt!*"

https://pdb2json.azurewebsites.net/api/SymFromName/x?symname=Ki*&name=ntoskrnl.exe&guid={dda812f4-ac28-4269-ab80-73d8423801a4}&age=1&PDB=ntkrnlmp.pdb&baseva=0xfffff80095e04000

## Find symbols by address "dds 0x123"

https://pdb2json.azurewebsites.net/api/SymFromAddr/x?symaddr=18446735280136572000&guid={dda812f4-ac28-4269-ab80-73d8423801a4}&age=1&PDB=ntkrnlmp.pdb&baseva=0xfffff80095e04000

## This one is special, .relocation data used for relocating and creating 1:1 mapping for disk PE from a memory version

https://pdb2json.azurewebsites.net/api/Relocs/x?name=ntoskrnl.exe&guid={dda812f4-ac28-4269-ab80-73d8423801a4}&age=1&timedate=0x595f24eb&vsize=0x889000&PDB=ntkrnlmp.pdb


# DIA interfaces to come soon.

## minimal DIA2 support + network service for pdb data 
The DIA2 thunk added soon, will allow .NET users to seamlessly use symbols on CORECLR


