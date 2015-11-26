The virtual machine that we run for this lab runs Scientific Linux 5.
More specifically, it runs a slim version of it. The file distributed by CERN does not exceed 15MB. It is build on a network drive and will need the network at all time.

Interested in going further with linux? Give it a try with one recent distribution (Fedora, Ubuntu, Mint, or other). Keep in mind that slc5 is more than 5 years old!

Linux is not much different from any operating system, but we will use a lot the console to navigate through the directories and issue commands. We then run in what is called a shell.

# Shell commands

 Some basic commands that will be useful:

    pwd (print current directory); 
    cd DIRECTORY (move to directory DIRECTORY) 
    ls [-ltrh] DIRECTORY (list files in directory DIRECTORY)
    cp [-r] FILE DIRECTORY (copy file FILE to directory DIRECTORY)
    mv FILE1 FILE2 (rename FILE1 into FILE2)
    rm [-ir] FILE (remove FILE)
    mkdir DIRECTORY (create new directory)

When navigating accross directories, remember that "." represents the current directory. ".." represents the parent directory. Compared to the OSes of the MS family, the directory separator is "/" instead of "\".

# Editing files

To edit files, you have several options:
* **vi or vim**   
   vi runs fully in the terminal. It is available on most of the UNIX-like systems, which makes it the default choice on many systems. MadGraph uses vi to edit the config files. A dedicated page on this wiki is available to help you start with vi.
* **emacs**   
   emacs is another very well known editor in the UNIX universe. It is more user-friendly than vi.
* **leafpad**   
   leafpad looks like the notepad in Windows. It is definitely the simplest and easiest editor in the list.

All the three can be launched directly from the terminal or from the "start menu" at the bottom left of the screen.

# About the copy/paste

If there is one thing easy in Linux, this is the copy paste. Just forget about ctrl-c/ctrl-v, that's not needed anymore. To copy, just highlight the text. It is "in the mouse". To paste, click on the central button (on the wheel).