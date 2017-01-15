Fedora 25 changes the default mechanism it uses to display windows to the user from X11 to Wayland. This has the consequence that the GUI toolkit rmsk2 is based on (in essence GTK3) has to support Wayland as a backend. Unfortunately GTK3 does not seem to work in the same way under Wayland as it does under X11. In some instances this may be intentional but in others the result looks a lot like a bug. Until now I was able to identify the following problems when the graphical simulators of rmsk2 (`enigma`, `rotorvis`) are run in a Wayland session under Fedora 25:

1. When starting `enigma` or `rotorvis` a default icon is shown in the Dash and the top bar instead of a picture of an Enigma.
2. When opening the Log Window it is not automatically placed to the right of the main window.
3. Starting with the second time warnings are written into the terminal window from which `enigma` was started when the "UKW Dora wiring ..." dialog is opened and closed several times.

All these problems do not occur when `enigma` or `rotorvis` are run in an X11 session under Fedora 25 (i.e. using the "Gnome under Xorg" option when logging in).


