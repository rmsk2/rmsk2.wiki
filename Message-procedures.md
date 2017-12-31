# Message procedures

When using rotor machines in the real world one has to adhere to a certain set of rules in order to make sure that the cryptographic security of the machines is not compromised. The most important rule is to limit the amount of ciphertext generated under the same machine settings that is available to an adversary. Therefore longer messages have to be broken up into parts and each part has to be encrypted using different machine settings. 

Ideally the settings used for any two message parts would be totally different. In practice the only setting that varied was the position of all settable rotors at the beginning of an encryption. All the other information was contained in key sheets that prescribed a daily setting of all these parameters. The way in which the intial rotor setting was generated and/or communicated to the receiver and the rules for formatting encrypted messages is called a message procedure.

Message procedures play a vital role in determining how difficult or easy it is to break a machine. The intial break into the Enigma by the polish Biuro Szyfrów in 1932 was facilitated by the message procedure that was used by the german armed forces up until May 1940.

# The enigproc.py program

The program `enigproc.py` implements four different message procedures each of which can be used with a subset of all the simulators implemented by rmsk2. In particular the message procedure that enabled the polish break in mentioned above is implemented for all Enigma like machines and can be used by specifiying the `pre1940` parameter for the `-t` option. Here the result of `enigproc.py -h`:

```
usage: enigproc.py [-h] [-i IN_FILE] [-o OUT_FILE] -f CONFIG_FILE
                   [-s SYS_INDICATOR] [-g GRUNDSTELLUNG] -t
                   {grundstellung,post1940,pre1940,sigaba} [-m]
                   {encrypt,decrypt}

A program that allows to en- and decrypt messages using rotor machines and one
of serveral message procedures.

positional arguments:
  {encrypt,decrypt}     Action to take. Encrypt or decrypt.

optional arguments:
  -h, --help            show this help message and exit
  -i IN_FILE, --in-file IN_FILE
                        Input file containing plaintext or ciphertext. If
                        missing data is read from stdin.
  -o OUT_FILE, --out-file OUT_FILE
                        Store output in file named by this parameter. Print to
                        stdout if not specified.
  -f CONFIG_FILE, --config-file CONFIG_FILE
                        Machine state (as created for instance by rotorstate)
                        to use.
  -s SYS_INDICATOR, --sys-indicator SYS_INDICATOR
                        System indicator to use. In case the system indicator
                        is a Kenngruppe it has to contain several (four) three
                        letter strings seperated by blanks.
  -g GRUNDSTELLUNG, --grundstellung GRUNDSTELLUNG
                        A basic setting or grundstellung if required by the
                        messaging procedure
  -t {grundstellung,post1940,pre1940,sigaba}, --msg-proc-type {grundstellung,post1940,pre1940,sigaba}
                        Type of messaging procedure
  -m, --modern-encoder  Use modern encoder.

Example: enigproc.py encrypt -f state.ini -i input.txt -s "dff gtr lki vfd" -t
post1940
```
