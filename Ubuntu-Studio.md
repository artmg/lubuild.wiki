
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


## Apps ##

```
ubuntu-restricted-extras   # apparently is slightly more up to date than xub..
# hplip (incl xsane) is installed but need QT4 fix from sys-apps-manual
cups-pdf
cifs-utils    # is this needed? libnss-mdns is already in there
tuxtype ktouch    # touch typing practice apps

# find notes on Rosegarden & lilypond ?

```


also
* libdvdread

Per User:

* dropbox
* 

### Real Time Support

Is this needed? See UbuntuStudioPreparation


### special config

* how to twist monitor 1 (rotate Left) grub and greeter ?

