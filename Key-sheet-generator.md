Here a screenshot of the key sheet generator as it used to create a key sheet for the KL7. The generator is not only able to create sheets for a single month, it can also generate sheets for a whole year.

![Screenshot of key sheet generator](https://github.com/rmsk2/rmsk2/wiki/keygen.png)

The generator allows to create sheets in HTML or text format. As an example the key list for a Services Enigma in text format can be found [here](https://github.com/rmsk2/rmsk2/wiki/1942_4.txt) and another for a KL7 [here](https://github.com/rmsk2/rmsk2/wiki/1962_7.txt). I have not figured out yet how to make GitHub show linked HTML files as HTML and not text, so we have to do without an HTML example for now.

In addition to create the key sheets, which are ultimately intended to  be used by a human operator of a simulated machine, the key sheet generator is also able to save the randomly generated machine states, from which the sheet contents was derived, as files which can be easily loaded by either enigma or rotorvis. To do that, the "Save state files" checkbox has to be checked.

In order to start the key sheet generator type:

    python3 keygen.py &
    