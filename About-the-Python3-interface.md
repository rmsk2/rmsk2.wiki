# Using the Python3 interface

As the most basic example I will give a step by step description about how to en/decrypt messages with a Typex machine in an interactive Python3 session. At first you obviously have to start the Python3 interpreter and import the `pyrmsk2.rotorsim` module.

    Python 3.4.2 (default, Oct  8 2014, 10:45:20) 
    [GCC 4.9.1] on linux
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import pyrmsk2.rotorsim as rotorsim
    >>> 

After that you have to start the so called TLV server which allows Python3 to use the C++ rotor machine implementations.

    >>> tlv_server = rotorsim.tlvobject.TlvServer()
    >>> tlv_server.start()
    >>> 

After that a file looking a lot like this `sock_tlvstream369e458dda` has been created in your home directory. It is the file system representation of the UNIX domain socket that is used for exchanging messages with between Python3 and the C++ world. If you end the interactive session without calling `tlv_server.stop()` this file is not deleted and you have to remove it manually. After that you can create a Typex TLV object.

    >>> state_proc = rotorsim.StateHelper(tlv_server.address)
    >>> typex_tlv_state = state_proc.get_default_state('Typex')
    >>> typex_tlv = rotorsim.RotorMachine(typex_tlv_state, tlv_server.address)
    >>> 
    >>> tlv_server.list_objects()
    ['rotorproxy:0']

The first statement creates an object that allows to generate machine states. This object is then used in the second statement to retrieve a default state for a Typex machine. The third then uses this state to instantiate a Typex object on the C++ side. This instance is denoted by the symbolic name `'rotorproxy:0'` as can be seen when querying the TLV server about the objects it knows. The object named `typex_tlv` represents the Typex on the Python3 side and is of type `RotorMachine`. The current machine configuration of this object can be retrieved by calling the `get_config()` method.

    >>> typex_tlv.get_config()
    {'reflector': 'arbycudheqfsglixjpknmotwvz', 'rotors': 'aNbNcRdNeN', 'rings': 'aaaaa', 'rotorset': 'defaultset', 'plugs': ''}
    >>> typex_tlv.get_rotor_positions()
    'aaaaa'

Documentation of the keywords used in this dictionary can be found [here](https://github.com/rmsk2/rmsk2/wiki/Command-line#configuration-information). As the default state does not seem to look terribly random you can use the `randomize_state()` method to instruct the Typex object to randomize itself.

    >>> typex_tlv.randomize_state()
    >>> typex_tlv.get_config()
    {'reflector': 'aobkcrdvexfygzhnimjplwqtsu', 'rotors': 'dReNaNgNbN', 'rings': 'zhbph', 'rotorset': 'defaultset', 'plugs': ''}
    >>> typex_tlv.get_rotor_positions()
    'vntnh'
    >>> 

Now on to actually doing en- and decryptions. As the Typex had a letters and a figures mode and both modes are supported by rmsk2 the following example shows how to use them. Assume you want to encrypt the text `please send more supplies. we need about 350 pairs of socks.` The character `>` is used to switch into figures mode und the letter `<` switches back to letters mode. The text to encrypt therefore has to look as follows: `please send more supplies>.< we need about >350< pairs of socks>.<`. Encrypting this text results in something similar to that:

    >>> plaintext = 'please send more supplies>.< we need about >350< pairs of socks>.<'
    >>> ciphertext = typex_tlv.encrypt(plaintext)
    >>> ciphertext
    'fpmdqubjzlwojrflzjahhxltpakfzvalpbqxovdpelllwussynogfbommflyldokfm'

The ciphertext can also be grouped nicely:

    >>> grouped_text = typex_tlv.group_text(ciphertext, True)
    >>> print(grouped_text)
    FPMDQ UBJZL WOJRF LZJAH HXLTP AKFZV ALPBQ XOVDP ELLLW USSYN
    OGFBO MMFLY LDOKF M
    >>> 

The second boolean parameter of the `group_text()` method instructs the method to format the text in uppercase. Now let's reset the rotor positions to `'vntnh'` and decrypt the ciphertext.

    >>> typex_tlv.set_rotor_positions('vntnh')
    >>> typex_tlv.decrypt(grouped_text)
    'please send more supplies. we need about 350 pairs of socks.'
    >>> 

Please take note that rmsk2 ignores all characters that are not in the input alphabet of the underlying machine (depending on its current state (encrypt/decrypt/letters/figures)). I.e. the blanks between the groups have been ignored by the underlying rotor machine. Finally we clean our stuff up:

    >>> typex_tlv.delete()
    >>> tlv_server.list_objects()
    []
    >>> tlv_server.stop()
    >>> 

One final tip with respect to the cleaning up. Both the `TlvServer` and the `RotorMachine` class offer `__enter__()`  and `__exit__()` methods which allow objects of these classes to interoperate with the `with` operator. Therefore this code 
  
    >>> machine_state = rotorsim.SG39State.get_default_state()
    >>> with rotorsim.tlvobject.TlvServer() as tlv_server, \
             rotorsim.RotorMachine(machine_state.render_state(), tlv_server.address) as machine
             ...

does create a `TlvServer` object, starts the TLV server, creates a `RotorMachine` object, uses it and in the end calls `delete()` on the `RotorMachine` object and stops the TLV server in a convenient and safe fashion. This should also ensure that UNIX domain socket files are never left behind even in case of errors and exceptions.

The Python3 interface is reasonably well documented. Documentation can be extracted from source code through Doxygen.

# A note about installation

## The easy solution

The easiest way to make use of the Python3 interface is to start your favorite terminal application change into the rmsk2 source directory or the `dist` directory and start an interactive session or the `keygen.py` and `keygencli.py` programs from this directory.

## System wide installation

If you feel that you have to install the modules in such a way that they are usable for all users you would have to copy the directory `pyrmsk2` or `dist/pyrmsk2` somewhere into your system wide module path. 

Additionally the `keygen.py` and `keygencli.py` programs (do not forget to add an appropriate shebang, execute permissions and maybe remove the `.py` ending) could go into a directory that is in your user's `PATH`. 

You also would have to [change](https://github.com/rmsk2/rmsk2/wiki/Key-sheet-generator#how-to-find-the-tlv-server) the `tlvobject.py` module in order to enable the Python3 interface to find the TLV server. If the C++ program implementing the TLV server (i.e. `tlv_rotorsim`) is in your user's `PATH` then the easiest way to achieve this would be to change the variable SERVER_BINARY from ./tlv_rotorsim to tlv_rotorsim.