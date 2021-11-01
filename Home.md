# Welcome to the LPHYS2131 wiki!

This project assembles material for the [LPHYS2131 lab at UCLouvain](https://uclouvain.be/cours-2021-lphys2131). 
This wiki also documents the three sessions of the laboratory and provides some additional information.

The results that are obtained in this lab can be compared to the published cross-section measurement for the Z and W at the LHC, at 7TeV, by the CMS collaboration:
[Measurement of the Inclusive W and Z Production Cross Sections in pp Collisions at sqrt(s) = 7 TeV](http://arxiv.org/abs/1107.4789)

To install, follow the instructions below:

1. Download the virtual machine Image v1.5.3 for 2011 CMS open data from http://opendata.cern.ch/VM/CMS#how
It is advised to increase the RAM to 4GB.
2. After booting, change the keyboard layout (if needed)
   - In the menu on the top left, select Settings/keyboard
   - In the Layout tab, select what you need (in UCLouvain we have Belgian keyboards)
3. (optional) In a standard terminal (black icon at the bottom of the screen), run the following command to install LibreOffice:
   - `echo -e 'password\n' | sudo -S -s yum install libreoffice-writer libreoffice-calc -y`
4. In a CMS terminal (black icon on the desktop), run the following two commands. Note that the second command starts with a dot followed by a space.
   - `git clone https://github.com/delaere/LPHY2131.git LPHYS2131`
   - `. LPHYS2131/install.sh`
Beware that this will download some 15GB of data and should not be interrupted.

This prepares the environment for the lab: 
- downloads samples files and example scripts
- installs CMSSW 5.3.32 (used for 2011 data processing)
- installs CMSSW 7.1.1 (used to setup the analysis environment)
- installs MadGraph 5
- installs Delphes 3.3.2
- installs Jupyter and the required python modules
- installs libreOffice Calc & Writer

## Credits:

Thanks to Liliya Milenska, Gilles Parez and Martin Michel for their help in preparing this activity during their internship in summer 2015.
Thanks to Victor Massart and Julien Touchèque for their help in porting the lab to 2011 data in summer 2016.
Thanks to Jérôme de Favereau, Pavel Demin and Michele Selvaggi for their support.
