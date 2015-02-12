If you haven't already you should visit [[Downloading and Configuring Cygwin]]

## Downloading SoX
You can find binaries and installers for [SoX](http://sox.sourceforge.net/) on [its sourceforge downloads page](http://sourceforge.net/projects/sox/files/sox/)
The current version the last time this page was updated was 14.4.1.
Download the version of SoX appropriate for your system.

## Adding SoX to your path
First, find the directory where SoX is installed. By default, this is probably `C:\Program Files (x86)\sox-14-4-1` or `C:\Program Files\sox-14-4-1`. In Cygwin, these will correspond to `cygdrive/c/Program\ Files(x86)/sox-14-4-1/` and `cygdrive/c/Program\ Files/sox-14-4-1/`, respectively.

Either in emacs, vim, or [Notepad++](http://notepad-plus-plus.org/), edit your .bash_profile to add these directories to your Cygwin path. If you're using Notepad++, you can find your .bash_profile in `C:\cygwin\username\home\`.

Add this to the bottom of your bash profile:

    export PATH=$PATH:cygdrive/c/Program\ Files/sox-14-4-1/

