# Message procedures

When using rotor machines in the real world one has to adhere to a certain set of rules in order to make sure that the cryptographic security of the machines is not compromised. The most important rule is to limit the amount of ciphertext generated under the same machine settings that is available to an adversary. Therefore longer messages have to be broken up into parts and each part has to be encrypted using different machine settings. 

Ideally the settings used for any two message parts would be totally different. In practice the only setting that varied was the position of all settable rotors at the beginning of an encryption. All the other information was contained in key sheets that prescribed a daily setting of all these parameters. The way in which the intial rotor setting was generated and/or communicated to the receiver and the rules for formatting encrypted messages is called a message procedure.

As communication networks normally were spilt up into separate keys or crypto nets, which had different daily settings, another important aspect of a message procedure is to enable the receiver to recognize the key or crypto net in which the message was sent without first having to decrypt the message. This was achieved by a special group called the system indicator. The cipher text groups used to communicate the initial rotor setting are called indicator groups.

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

# The Grundstellung procedure

This procedure is available for all machines that are implemented by rmsk2 and is some ways the most simple. Key sheets using this procedure contain a Grundstellung or basic setting for all settable rotors of the machine. Let the number of settable rotors be k. The operator then chooses a random k letter string which is sent in the clear to the recipient. In order to determine which rotor position is to be used when starting the encryption the sender sets up the machine in such a way that its settable rotors are at the Grundstellung. The operator then encrypts the random k letter string using the Grundstellung. The resulting k letter encryption result is then used as the starting position for encryption of the message body. Historically this procedure was used with the Nema and (in priciple even though not in detail) with the KL7. 

The other way to do this is to choose a random rotor starting position, encrypt it under the basic setting and send the encryption result to the receiver. Historically this was also used with some machines. What I like about the procedure implemented in rmsk2 is that it does not establish any usable relations between the machine settings and the indicator groups for most machines (see also below). And more importantly the machine itself is used to mitigate operator errors stemming from stereotypical and non random selection of indicator groups.

## Grundstellung and SIGABA

The manuals describing the use of the SIGABA require that the letters O and Z are not used for rotor starting positions. Z was used to encode the blank character and O as the official zero position. When using rmsk2's Grundstellung procedure one therefore has to make sure that the encryption result of the randomly chosen indicator does not contain the offending characters. On top of that the indicator group consists only of five characters. The resulting rotor positions are used as the starting positions for cipher and control rotors. The index rotors are not set through the message procedure.

## Grundstellung an Typex

Typex has three special characters (X, Z and V) which are used for the blank character and letter shifts. These three characters therefore must not appear in the encrypted indicator.

## Grundstellung and SG39

The SG39 has four rotors and three pin wheels. The three pin wheels have lettered positions. The maximum positions for the pin wheels are in the proper sequence Y, W and U. An indicator group has 10 random characters. Of the encryption result the first four letters are used as the starting position of the wired rotors. The remaining six are searched for the first character that is <= Y skipping everyting >= Y. In the remaining characters on <= W is searched and in the remaining a letter <= U has to appear. If such characters can not be found another indicator has to be generated.

## Example

The following message is encrypted using a Nema with the Grundstellung procedure. The command used is 

```
./enigproc.py encrypt -i inputfile.txt -f NEMAstate.ini -s GTZUJ -g asefghkihz -t grundstellung
```

The resulting output looks as follows. The message has been split into three parts. The header data is separated by = signs. The first part is the system indicator (here GTZUJ). This is followed by the number of the message part and the full number of all message parts (for instance 1/3). After that we see the number of groups in the message part (here 70) and finally the indicator group.

```
GTZUJ = 1/3 = 70 = QEVBVXPHTJ =

HPREY SUPQC KNWBU MFZON SQSRA FDRAL XFPGA USTCE SPUFR HPCBH
MBYTZ OBKRF YUSQB SFGGY USISG FKVIF FCTNR OJIUL BTHFH OSKNH
IUZTD YULVY IISAQ XEWIP GJVKV NKOED MDXBH QQGGO WYQLJ NDBYX
OSAFX KDBJQ KALPD CTPJQ HSDXZ WNBKD XFQYL FRNSS LJHMR EVTVX
XYDZK PWLAE HCYKG QDDMQ BSPZV AUGIX CAZMJ ZIKOB PYDWQ SUZOZ
MQBEW MWVYT QXWTJ QZUXC LNOJQ LPCYO TTZFU BEZFM DNJST QAOAU
RQTZK GXCZG VSXZS QKPWE AKJVI KKLVY NFMJX UEBVR KGANX GZGFT

GTZUJ = 2/3 = 70 = TOXGAHUBRI =

LKFYS ACVYY LUQZV OFEVZ EBPQF RWIEG WLFPC ALBAL PJDQQ ZYEBA
EUEHD ZXJIC QCFQN ZNNRD MPUFM TUYNM AERRA HPOUO CBZNN NNPUS
FXWSD WEBNK NRGKH OSQDP KGPCM VBADU ZUWKJ OMFZY IEIWS OBWXZ
YAPSA CNUAH HDVZG JUHWZ WADJE SGGVP UUTIJ KAQZB IILSJ AHVJW
FIAIO EJVFI YJAOC PRSTZ AXSOL IUAUE BILTW RUQRU GYXZO JEEAY
SFWFD ICZTE ESROB EGFLE CHLMD KGJMG YXOQI JZSLS HIOYT YQPQP
OKZGV STMHH KVOFC EMACR GDFHH ZNMZJ ZORQY UILCZ ENVJH VNLAB

GTZUJ = 3/3 = 34 = RTEILDNNVI =

FEQUQ KFOFR SXGCZ INMGX FLGUR MBGAS QLWQT ZKKAC UQGNR ORGBU
ILZCC XBPAN PXYHV QJIVU TYWOX MDRTM OWXBT CNXWO CXESF YWXXU
TRJHT FCQLO OUTDG CUPDX PDOLR NVGLS UKIAX OJKUH UPEMR YBFPP
RBSYO RZFXG MNQQH MZ

```


