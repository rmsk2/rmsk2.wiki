# About

This software aims to provide a C++ framework for implementing graphical rotor machine simulators for the Linux operating system. It was implemented using [gtkmm](http://www.gtkmm.org) and has been tested on Debian 12 and 13 as well as Ubuntu 22.04 LTS and Ubuntu 24.04 LTS. Cryptographically accurate simulators for several Enigma variants and other rotor machines are included. The following machines are implemented by the program `enigma`:

- Enigma M4 ([Screenshot](https://github.com/rmsk2/rmsk2/blob/master/doc/enigma/m4_sim.png))
- Enigma M4 with Schreibmax printer ([Screenshot](https://github.com/rmsk2/rmsk2/blob/master/doc/enigma/m4_schreibmax.png))
- Enigma M3
- Wehrmacht or Services Enigma ([Screenshot](https://github.com/rmsk2/rmsk2/blob/master/doc/enigma/enigma_services.png))
- Enigma Uhr can be used with all machines that were "Uhr capable"
- Enigma KD
- Abwehr Enigma
- Railway Enigma
- Tirpitz Enigma

Additionally simulators for these rotor machines are implemented by the application `rotorvis`:

- SIGABA (CSP889 and CSP2900 variants) ([Screenshot](https://github.com/rmsk2/rmsk2/blob/master/doc/rotorvis/sigaba.png))
- Nema ([Screenshot](https://github.com/rmsk2/rmsk2/blob/master/doc/rotorvis/nema.png))
- Typex ([Screenshot](https://github.com/rmsk2/rmsk2/blob/master/doc/rotorvis/typex.png))
- Schlüsselgerät 39 ([Screenshot](https://github.com/rmsk2/rmsk2/blob/master/doc/rotorvis/sg39.png))
- KL7 ([Screenshot](https://github.com/rmsk2/rmsk2/blob/master/doc/rotorvis/kl7.png))

For longer messages or for experiments that require a level of automation or scriptability [generic command line tools](https://github.com/rmsk2/rmsk2/wiki/Command-line) (`rotorsim` for message processing and `rotorstate` for generating and saving rotor machine states) for all machines implemented by `rotorvis` and `enigma` are part of the package.

If you want to run your own encrypted communications network with your friends rmsk2 also contains a [key sheet generator](https://github.com/rmsk2/rmsk2/wiki/Key-sheet-generator) for all simulated machines which allows you to generate text or HTML files that specify random machine settings. In case you want to simplify message encryption and decryption there is also a program `enigproc.py` that allows you to generate messages following the (at least in the case of the Enimga) original [procedures](https://github.com/rmsk2/rmsk2/wiki/Message-procedures) used with the simulated machines. 

A [Python3 interface](https://github.com/rmsk2/rmsk2/wiki/About-the-Python3-interface#using-the-python3-interface) to the C++ implementation of all the rotor machines is also provided. This Python3 interface has been utilized to implement the key sheet generator.

Finally help files in mallard format (http://projectmallard.org/) are included with the simulators that describe how to operate them. Documentation for the command line simulators and the key sheet generator is provided through this Wiki.

This software was written between 2008 and 2020 by Martin Grap (rmsk2@gmx.de) and is licensed under the Apache 2.0 license (http://www.apache.org/licenses/LICENSE-2.0). 

Look [here](https://github.com/rmsk2/rmsk2/wiki/Why-am-I-doing-this%3F) for my motivation for developing this software.

# A cautionary note

Even though this should be obvious I want to stress that while the simulators implemented by rmsk2 are cryptographically as accurate as possible with respect to the real machines they are purely intended for research, education or entertainment (well, if stuff like that entertains you). Generally rotor machine ciphers are even today by no means trivial to break but if you need strong cryptographic security look somewhere else.

# Dependencies

On a clean Debian, Raspbian or Ubuntu installation you have to additionally install the following packages in order to be able to build rmsk2 and the simulators.

    apt-get install scons
    apt-get install g++
    apt-get install git
    apt-get install libgtkmm-3.0-dev
    apt-get install libboost-dev
    apt-get install libboost-system-dev
    apt-get install libboost-program-options-dev
    apt-get install libboost-regex-dev
    apt-get install doxygen
    apt-get install yelp (Raspbian only)

# Directory layout

Rmsk2's source code is contained in a directory which is structured as follows:

    ---./                       Source code 
       +---doc                  Directory where documentation is created and 
       |    |                   maintained
       |    +---enigma          Mallard help files for enigma simulator
       |    +---keygen          Mallard help files for the keysheet generator
       |    +---rotorvis        Mallard help files for rotorvis
       +---doxygen              Directory for documentation extracted by Doxygen
       |    +---html            Source code documentation in HTML format as
       |                        extracted by Doxygen 
       +---pyrmsk2              Directory where the modules making up the Python3
       |                        interface are created and maintained
       +---dist                 Directory which contains a usable binary
            |                   distribution of enigma and rotorvis
            +---pyrmsk2         Modules making up the Python3 interface
            +---doc             Documentation intended for distribution 
                 +---enigma     Mallard help files for enigma simulator
                 +---keygen     Mallard help files for the keysheet generator                 
                 +---rotorvis   Mallard help files for rotorvis       

# Building and extracting documentation

## Building Enigma and rotorvis

Rmsk2 uses scons (http://www.scons.org/) as its build tool. After installing the dependencies as mentioned above, you have to change into the source code directory of rmsk and simply type

    scons

in order to build the programs `enigma`, `rotorvis` (and others). This is equivalent to executing `make all` if GNU make would have been used as a build tool. The analogue of `make clean` is

    scons -c

There is currently no analogue for `make install` and it may not be needed as `rotorvis` and `enigma` can be run from the build or dist directories.

The build information is contained in the file called `SConstruct`. It describes the targets and their dependencies. Additionally it allows to configure the build process. Currently there are several features that can be configured.

The first is where the simulators look for their help files. In `SConstruct` you find the following section enclosed in the comment lines `# -— Build configuration variables -—`

    # Uncomment and modify the following statement if you want to 
    # put the help files at a fixed path. Default behaviour is to 
    # use the same directory in which the program binary resides.
    #rmsk_defines['RMSK_DOC_PATH'] = quote_path('/usr/share/doc/rmsk2')

If you uncomment and modify the line

    rmsk_defines['RMSK_DOC_PATH'] = quote_path('/usr/share/doc/rmsk2') 

then you can specify a fixed path which is used by the simulators to determine the location of the help files. This is intended if you prefer to install `enigma` and `rotorvis` globally for all users as is the standard in the UNIX-world. The default behaviour is to look for a `doc/enigma` or `doc/rotorvis` directory in the same directory where the program binary resides. This allows to use the simulators in a fashion that has come to be known as a 'portable application' that requires no installation whatsoever.

The second feature deals with the simulated properties of the Schlüsselgerät 39 (SG39) machine. Pictures of the SG39 show that its keyboard has a space key but it remains unknown whether this was used during normal operation or only in combination with a teleprinter.

    # Build SG39 with an asymmetric keyboard/printing device using 'Q' as space
    #rmsk_defines['SG39_ASYMMETRIC'] = 'asym'

Comment out the previous line in `SConstruct` in order to simulate a functional space key when building the SG39 simulator. In this case it is assumed that the letter Q was used as a stand in for the blank character when encrypting a message. Additional build configuration variables:

    # Include Enigma variants in rotorvis
    #rmsk_defines['INCLUDE_ENIGMA'] = 'enigma'

Uncomment the previous line in order to include three Enigma variants (M3, M4 and Services) in `rotorvis`.

    # Build Typex with a dual printer
    rmsk_defines['TYPEX_DUAL_PRINTER'] = 'typexdual'

Comment out the previous line to build the graphical Typex simulator without a dual printer.

    # Build all Enigma simulators without visualized plugboard
    #rmsk_defines['ENIGMA_NO_PLUGBOARD'] = 'noplugboard'
    
If the previous line is uncommented the visualization of the plugboard is removed.

**Note**: When compiling under Debian 12 a pointer use after free is detected in a `cairomm` header file and a corresponding warning is generated. This happens outside of my code and I am not sure whether I can do anything about that.

## Extracting documentation from source code

Doxygen can be used to extract documentation from rsmk2's source code. Simply issue the command

    doxygen

and point your browser to the file `doxygen/html/index.html`. It is recommended to execute Doxygen on
a clean source directory, i.e. after `scons -c` has been executed. Otherwise Doxygen includes the documentation
for some Python3 modules twice. Once for the `.py` files in the `pyrmsk2` directory and once for the files in
the `dist/pyrmsk2` folder. 

## Building a debug version

In order to build a debug version of rmsk2 use the following command:

    scons debug=1

If your previous build did not contain debug information you also should clear all the created binaries by executing

    scons -c

before rebuilding the project. The same is true when you switch from a debug build to a release build.

## Running unit tests

The python3 program `pytester.py` can be used to run unit tests. There are tests for several parts of the project which can be run individually but `pytester.py` can also be used to run all defined unit tests in one go. Calling `pytester.py` without any parameters outputs the following information:

```
usage: ./unittest all | test1 test2 ...

Known tests:
============
rmsk
TLV
rotorsim
CLI
random
```

Simply use `python3 pytester.py all` to run all unit tests or use any subset of `rmsk, TLV, rotorsim, CLI or random` to run the tests for the specified subprojects. Here a short description of what is tested in each case

- rmsk: Verifies that the C++ implementation of the rotor machines is cryptographically accurate.
- TLV: Tests whether the TLV infrastructure which forms the basis for the Python3 interface functions properly.
- rotorsim: Tests whether the Python3 interface works as intended.
- CLI: Tests whether the command line simulator works as intended
- random: Verifies that generating random permutations and strings through the Python3 interface works.

It has to be noted that when executing `pytester.py` the rmsk2 source directory has to be the current working directory. If this is not the case some tests will fail. 

## Distributing and installing rmsk2

While building the project scons automatically copies the specified output files into the `dist` subdirectory from where they can be tar'ed and gzip'ed in order to create a binary distributable. Use

    scons install

to initiate that step manually. Executing `scons -c` also clears the `dist` directory.

The easiest way to "install" rmsk2's C++ programs (i.e. `enigma`, `rotorvis`, `rotorsim`, `rotorstate` and `tlv_rotorsim`) is to unpack the above mentioned archive into a directory of your choice and call the programs from there (see [here](https://github.com/rmsk2/rmsk2/wiki/About-the-Python3-interface#a-note-about-installation) for installation of the Python3 modules). If you do that then the other users on your system are probably unable to use rmsk2, which may or may not be a problem.

In order to install rmsk2's C++ programs system wide you have copy them to a directory that is in the user's `PATH`. Additionally you should copy the `doc` directory to an appropriate location like `/usr/share/doc/rmsk2` and build rmsk2 with a fixed documentation path (see [here](https://github.com/rmsk2/rmsk2/wiki#building-enigma-and-rotorvis)).

# The big picture

The source of rmsk2 is organized in four subsystems: crypto, GUI, application and TLV. The crypto subsystem contains the "naked" simulators and cryptographic primitives that are needed to implement them. Here all of the cryptography is happening.

On top of that sits the GUI subsystem. This system implements the visualization of the rotor machines. I.e. it deals mostly with drawing all the elements like the keyboard, the lamp board, the rotor windows and so on.

We also have the application subsystem that implements all the functionality that is needed to embed the GUI simulator in a full fledged gtkmm (http://www.gtkmm.org) application. It provides the user interface that allows the user to configure the underlying rotor machines, saving and restoring the state of the simulator and so on.

Finally there is the TLV subsystem which provides a simple remote procedure call facility which is used to implement a python3 interface for part of the functionality contained in the crypto subsystem.

In the source documentation that can be exctracted by doxygen (http://www.stack.nl/~dimitri/doxygen/) classes belonging to the GUI, TLV and application subsystems are marked accordingly "... a GUI/TLV/application class ...". Classes that are not specially marked belong to the crypto subsystem.

# Stuff that remains to be done

Currently the simulators only provide a user interface in English therefore some future version has to be properly internationalized. The graphics also is rather basic and could use some improvement.

[Other ideas and notes](https://github.com/rmsk2/rmsk2/wiki/Notes)
