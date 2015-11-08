
## background ##

This setup starts with a clean standard, full Ubuntu Studio 15.10 installation

## Keyboard shortcuts

* Super-P for screen switch
    * already set up by default in XFCE
* CTRL-ALT-T for Terminal
    * XFCE shortcut appears set up for xfce4-terminal, but it does not work!
* 
* 

## system

```
### Graphic options at startup
# test if this machine uses graphic drivers requiring ...

# add option   nomodeset 
sudo gedit /etc/default/grub

sudo update-grub
```

check which VBE modes can be used with GRUB_GFXMODE to rotate Monitor 1 Left in grub

How can I rotate monitor in greeter (desktop login) ?


## Apps ##

```
#### prepare for unattended install
# credit https://github.com/artmg/lubuild/blob/master/app-installs.bash
sudo debconf-set-selections <<EOF
msttcorefonts msttcorefonts/defoma note
ttf-mscorefonts-installer msttcorefonts/accepted-mscorefonts-eula boolean true
ttf-mscorefonts-installer msttcorefonts/present-mscorefonts-eula note
EOF

#### installs
sudo apt-get install -y ubuntu-restricted-extras   # apparently is slightly more up to date than xub..
sudo apt-get install -y gstreamer0.10    # media codecs for listening to or watching mpeg / dvd etc
sudo apt-get install -y cups-pdf
sudo apt-get install -y cifs-utils       # is this needed? libnss-mdns is already in there
sudo apt-get install -y tuxtype ktouch   # touch typing practice apps
sudo apt-get install -y python3-pyqt4    # hplip (incl xsane) is installed but need QT4 to fix GUI
# alternatives
# sudo apt-get install -y vlc
# not used for now...
# rosegarden - alternative to LMMS
# lilypond - alternative to musescore 

#### setup

sudo /usr/share/doc/libdvdread4/install-css.sh 
sudo hp-setup


```


### Per User ###

```
# install dropbox
https://github.com/artmg/lubuild/blob/master/user-apps.bash

# When you add user accounts, ensure you add them to the **audio** group
sudo usermod -a -G audio,video,plugdev,netdev,fuse,lpadmin,scanner  login_id_of_user

```

### Real Time Support

```
sudo mv /etc/security/limits.d/audio.conf(.disabled,)
# help - https://help.ubuntu.com/community/UbuntuStudioPreparation
```


## file formats ##

* WAV - used for recordings and samples

* MID - generic MIDI files
* SMF - alternative MIDI container (Standard Midi File)

* CSD - CSound files contain both Score and Orchestra (instruments as functions) elements
* LilyPond - score format for engraving musical notation or outputing MIDI
* MusicXML - notation format

* AIFF - may contain recordings, samples and MIDI-style "Apple Loops" http://en.wikipedia.org/wiki/Audio_Interchange_File_Format#AIFF_Apple_Loops
* REX2 - compressed audio sample loops with tempo matching markers

open source DAW formats
* RGD - Rosegarden

proprietary Digital Audio Workstation (DAW) software formats
* A?? - Albeton - various files for https://www.ableton.com/en/articles/filetypes-used-by-ableton/
* LOGIC - Apple Logic Pro (originally C-Lab)
* REASON - PropellerHeads Reason 
* FL_STUDIO - previously known as Fruity Loops
* Native Instruments - "Komplete" 

see also:
* http://www.native-instruments.com/en/products/komplete/drums/battery-4/sample-formats/
