# The GUI version

Here a screenshot of the key sheet generator as it used to create a key sheet for the KL7. The generator is not only able to create sheets for a single month, it can also generate sheets for a whole year.

![Screenshot of key sheet generator](https://github.com/rmsk2/rmsk2/wiki/keygen.png)

The generator allows to create sheets in HTML or text format. As an example the key list for a Services Enigma in text format can be found [here](https://github.com/rmsk2/rmsk2/wiki/1942_4.txt) and another for a KL7 [here](https://github.com/rmsk2/rmsk2/wiki/1962_7.txt). I have not figured out yet how to make the GitHub Wiki show linked HTML files as HTML and not text, so we have to do without an HTML example for now.

In addition to create the key sheets, which are ultimately intended to  be used by a human operator of a simulated machine, the key sheet generator is also able to save the randomly generated machine states, from which the sheet contents was derived, as files which can be easily loaded by either `enigma`, `rotorvis` or `rotorsim`. To do that, the "Save state files" checkbox has to be checked.

In order to start the GUI key sheet generator type:

    python3 keygen.py &

while in the rmsk2 source or `dist` directory.

# The command line version

There is also a command line version of the key sheet generator which is implemented in the Python3 module  `keygencli.py`. By executing `python3 keygencli.py -h` (again while being in the rmsk2 source or `dist` directory) you can retrieve the following usage information:

```
usage: keygencli.py [-h] -y YEAR [-m {1,2,3,4,5,6,7,8,9,10,11,12}] -n NET -c
                    CLASSIFICATION [-s] [-o DIRECTORY NAME] [--html]
                    [--tlv-server TLV_SERVER]
                    [-t {grundstellung,post1940,pre1940,sigaba}]
                    [--load-set LOAD_SET]
                    {M3,Services,M3D,ServicesD,ServicesUhr,M4,Railway,Abwehr,KD,Tirpitz,Typex,TypexY269,TypexPlugsY2695,NemaWar,NemaTraining,CSP889,CSP2900,KL7,SG39}

keygencli.py 3.6.1. A key sheet generator for rotor machines.

positional arguments:
  {M3,Services,M3D,ServicesD,ServicesUhr,M4,Railway,Abwehr,KD,Tirpitz,Typex,TypexY269,TypexPlugsY2695,NemaWar,NemaTraining,CSP889,CSP2900,KL7,SG39}
                        Type of machine to generate a keysheet for

optional arguments:
  -h, --help            show this help message and exit
  -y YEAR, --year YEAR  Year to appear on sheet
  -m {1,2,3,4,5,6,7,8,9,10,11,12}, --month {1,2,3,4,5,6,7,8,9,10,11,12}
                        Month to appear on sheet. Sheets for a whole year are
                        generated when this option is not specified.
  -n NET, --net NET     Net name to appear on sheet
  -c CLASSIFICATION, --classification CLASSIFICATION
                        Classification level to appear on sheet
  -s, --save-states     Save machine states for each day of the month in
                        output directory.
  -o DIRECTORY NAME, --out DIRECTORY NAME
                        Store keysheet and optionally state files in directory
                        as named by this option and not stdout.
  --html                Generate HTML not text output
  --tlv-server TLV_SERVER
                        Path to TLV server binary
  -t {grundstellung,post1940,pre1940,sigaba}, --msg-proc-type {grundstellung,post1940,pre1940,sigaba}
                        Type of message procedure
  --load-set LOAD_SET   File name of rotor set to load. Optional.
```

As an example, in order to print a KL7 key sheet for January 1957 in text format to the console for use in a key named 'Key Nr. 455' that is top secret you would issue the command:

    python3 keygencli.py KL7 -y 1957 -m 1 -n "Key Nr. 455" -c "TOP SECRET" -t grundstellung

# Using custom rotor sets

The `rotorstate` tool allows to generate randomized custom rotor sets by using the `--rand-set` option. Both the command line and GUI version of the key sheet generator can make use of these custom rotor sets. In order to instruct the command line version of the key sheet generator to use a custom rotor set use the `--load-set` option. The GUI version lets you optionally choose a file containing rotor set data through the Rotor set to load edit box. It has to be noted that a custom rotor set leaves no real footprint in the key sheets genereated by the GUI and command line programs. It is only relevant when saving the machine states along with the key sheets. These states are generated using the loaded rotor set data if so desired by the user.

# How to find the TLV server

In the command line version of the key sheet generator the `--tlv-server` option allows you to explicitly specify the full path to the binary of the program `tlv_rotorsim`, which contains the C++ part of the rmsk2 Python3 interface (the so called TLV server). If this option is omitted the following algorithm is used to determine the location of the TLV server:

1. Set `./tlv_rotorsim` as full path of the TLV server.
2. If there is an environment variable `TLVSERVER` use its contents as full path of the TLV server binary.
3. If there is a file `.tlvserverpath` in the users home directory then the contents of this file is used as the full path of the TLV server binary.

This means that if there is a `.tlvserverpath` file and a `TLVSERVER` environment variable then the `.tlvserverpath` file takes precedence. The same algorithm is also used by the GUI version of the key sheet generator. If you want to change this behavior you have to modify the function `get_tlv_server_path()` or the variable `SERVER_BINARY` in the Python3 module [tlvobject.py](https://github.com/rmsk2/rmsk2/blob/master/pyrmsk2/tlvobject.py).
