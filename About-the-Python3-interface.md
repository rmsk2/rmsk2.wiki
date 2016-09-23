# Using the Python3 interface

Here I will add some examples for using the Python3 interface.

# A note about installation

I am currently in the process of devising a strategy of how to make installation of the Python3 modules as unobtrusive as possible.

## The easy solution

In the meantime the easiest way to make use of the Python3 interface is to use your favorite terminal application change into the rmsk2 source directory or the `dist` directory and start an interactive session or the `keygen.py` and `keysheetgen.py` programs from this directory.

## System wide installation

If you feel that you have to install the modules in such a way that they are usable for all users you would have to copy the modules:

    enigrotorset.py 
    keygenicon.py      
    keysheetgen.py 
    rotorrandom.py  
    rotorsetdata.py  
    rotorsim.py  
    tlvobject.py
    
somewhere into your system wide module path (where they would clutter up that directory). Additionally the `keygen.py` (with an added shebang) program could go into a directory that is in your user's `PATH`. You also would have to [change](https://github.com/rmsk2/rmsk2/wiki/Key-sheet-generator#how-to-find-the-tlv-server) the `tlvobject.py` module in order to enable the Python3 interface to find the TLV server.
