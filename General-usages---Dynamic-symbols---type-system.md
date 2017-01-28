#  Traditional symbolic memory analysis

Microsoft Debug Interface Access (msdia) is used to parse PDB inputs into dynamic language runtime objects for use in Iron Python.

## Using it
```python
_LDR_DATA = proc.xStructInfo("_LDR_DATA_TABLE_ENTRY", _LDR_DATA_ADDR)
        if Verbose:
            print "Loaded Base: 0x" + _LDR_DATA.DllBase.Value.ToString("x") + " Length: 0x" + _LDR_DATA.SizeOfImage.Value.ToString("x8") + " \t Module: " + _LDR_DATA.FullDllName.Value
        modlist.append(_LDR_DATA)
        _LDR_DATA_ADDR = _LDR_DATA.InLoadOrderLinks.Value
        if _LDR_DATA_ADDR == ModLinkHead:
            return modlist
```

After acquiring an inVtero process object (use Scan() to get these).  You can access the xStructInfo method which has a number of overrides, but in general will extract information from underlying symbols into an easy to use python object.  Including automatic string marshaling, type value extraction (use .Value or .Address for Value or Pointer info) and other neat stuff that allows you to replicate anything that can be written for WinDBG, volatility or ReKall.

The prototype for calling is to pass a string symbol for the typedef name, address to load from (remote memory) and or other options for varying kernel modules (i.e. load from tcpip or other module).


