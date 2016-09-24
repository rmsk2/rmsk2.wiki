# Using the Python3 interface

Here I will add some examples for using the Python3 interface.

# A note about installation

## The easy solution

The easiest way to make use of the Python3 interface is to use your favorite terminal application change into the rmsk2 source directory or the `dist` directory and start an interactive session or the `keygen.py` and `keygencli.py` programs from this directory.

## System wide installation

If you feel that you have to install the modules in such a way that they are usable for all users you would have to copy the directory `pyrmsk2` or `dist/pyrmsk2` somewhere into your system wide module path. 

Additionally the `keygen.py` and `keygencli.py` programs (do not forget to add an appropriate shebang, execute permissions and maybe remove the `.py` ending) could go into a directory that is in your user's `PATH`. 

You also would have to [change](https://github.com/rmsk2/rmsk2/wiki/Key-sheet-generator#how-to-find-the-tlv-server) the `tlvobject.py` module in order to enable the Python3 interface to find the TLV server. If the C++ program implementing the TLV server (i.e. `tlv_rotorsim`) is in your user's `PATH` then the easiest way to achieve this would be to change the variable SERVER_BINARY from ./tlv_rotorsim to tlv_rotorsim.