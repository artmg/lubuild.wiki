

==Encrypted Volumes==

===Using Existing Volumes===

 # current instructions are
 #  cryptsetup -c aes-xts-plain -s 512 luksFormat
 # for new volumes consider
 # PBKDF2-sha256 aes-xts

 # plain dm-crypt might not be so useful - see plain vs LUKS section
 # http://code.google.com/p/cryptsetup/wiki/FrequentlyAskedQuestions
 # 

 mkdir ~/bin
 cat <<-EOF! > ~/bin/volumes_open.sh
 #!/bin/bash
 sudo losetup /dev/loop0 /media/Windows/Wallet/ws.vol
 sudo losetup /dev/loop1 /media/Windows/Wallet/jtb.vol
 EOF!
 cat <<-EOF! > ~/bin/volumes_close.sh
 #!/bin/bash
 sudo losetup -d /dev/loop0
 sudo losetup -d /dev/loop1
 EOF!
 chmod +x ~/bin/volumes_open.sh
 chmod +x ~/bin/volumes_close.sh
 cat <<-EOF! > ~/Desktop/Volumes_Open.desktop
 [Desktop Entry]
 Encoding=UTF-8
 Type=Application
 Name=Volumes_Open
 Exec=${HOME}/bin/volumes_open.sh
 Terminal=true
 EOF!
 cat <<-EOF! > ~/Desktop/Volumes_Close.desktop
 [Desktop Entry]
 Encoding=UTF-8
 Type=Application
 Name=Volumes_Close
 Terminal=true
 Exec=${HOME}/bin/volumes_close.sh
 EOF!

== Encrypted Home Folders ==


====Safe User====

* Create a new user account and choose to encrypt the home folder
* Use a strong passphrase as the user logon password, as this is the key who's entropy determines the strength of the encryption against brute force

With previous versions it was much harder - here are some notes for posterity

uses pam_mount to authenticate the user and use their password to mount the cryptoloop device
 http://blog.felipe-alfaro.com/2006/08/19/encrypted-home-on-ubuntu-using-cryptoloop/

using pam_mount to encrpyt at a block file with LUKS or alternatively file by file with ecryptfs (the way the ubuntu encrypts user homes) - http://www.mayrhofer.eu.org/encrypted-home-dirs - EncFS may be a file-level alternative

Background on Ubuntu Encryption - mentions some of the folders that may contain sensitive data outside of the home folder - https://help.ubuntu.com/community/EncryptedFilesystemHowto

To later see the contents of the encrypted home from elsewhere...
 http://askubuntu.com/questions/238047/how-do-i-mount-an-encrypted-home-directory-on-another-ubuntu-machine
 https://help.ubuntu.com/community/EncryptedPrivateDirectory#Live_CD_method_of_opening_a_encrypted_home_directory

See Hardware for enabling hibernate with encrypted swap

====Ubuntu Live Persisent Encrypted Home====


Q? Can the new user have a mount passphrase without needing a user login password?

G?: ecryptfs FAQ

G?: persistent casper ecryptfs encrypted home 

G?: Subject: [Bug 545570] Re: Oops when mounting ecryptfs on
persistent live usb	system - msg#64799

!!!!!!!!!
 https://bugs.launchpad.net/ecryptfs/+bug/1021376
"mount: Operation not permitted" on every login or after ecryptfs-mount-private on persistent USB

!!!!!!!!!!
 http://web.archiveorange.com/archive/v/PqQ0RHxJfbrKzoNQuG6E
[NEW] Oops when mounting ecryptfs on persistent live usb system 

?????????
 http://ubuntuforums.org/archive/index.php/t-1882157.html


 http://forumarray.com/ubuntu-home-directory-not-decrypting-on-login-1004-ecryptfs-668050
CRAP aggregator, but has similar Qs as mine for more learning


 https://help.ubuntu.com/community/EncryptedHome
ABOUT 

 http://bodhizazen.net/Tutorials/Ecryptfs/
LOADS ABOUT encrypted homes, put SIMPLY

e.g. How to use F6 Esc to add 'user-setup/encrypt-home=true' during a Full Install 


 http://askubuntu.com/questions/239503/how-to-log-in-after-logout-in-l-ubuntu-live-persistent-usb
States that Lubuntu 12.10 used and new user added, and only issue was that couldn't log BACK on with builtin (lubuntu) account unless rebooted

 http://ubuntuforums.org/showthread.php?t=1702816
mentions CLI for creating encrypted homed user requires ecryptfs-utils and is...
    sudo adduser --encrypt-home username

to encrypt later use ecryptfs-migrate-home   - doh!

 http://blog.dustinkirkland.com/2011/04/introducing-ecryptfs-recover-private.html
and run 'sudo ecryptfs-recover-private' from LiveUSB to recover data from encrypted home 

 https://wiki.ubuntu.com/LiveUsbPendrivePersistent
explains how to partition USB stick for Persistent Live in early ubuntu versions - may give some ideas if encrypted home cannot go inside casper drive

 http://members.iinet.net/~herman546/p19.html
Blow-by-blow how to install ubuntu to a USB drive with encryption (full installation and full encryption)

 http://manpg.es/ecryptfs-setup-swap
If you want to encrypt swap use  ecryptfs-setup-swap to alter /etc/fstab and /etc/crypttab that ensure your swap space is encrypted at every boot

 https://help.ubuntu.com/community/EncryptedFilesystemsOnRemovableStorage
using cryptsetup to encrypt whole filesystems - not much use :(

 http://ubuntuforums.org/showthread.php?t=1014968&p=6466219#post6466219
mentions that setting a password for the live session user makes the account unusable - this is aimed at the auto session user but may apply to others in persistent live?? Unfortunately no explanation is given :(


 http://shallowsky.com/blog/linux/install/ubuntu-persistent-live-cd.html
Vague mention of issues with password entry when creating users in Ubuntu Oneric

 research - http://shallowsky.com/blog/linux/install/ubuntu-persistent-live-cd.html
Vague mention of issues with password entry when creating users in Ubuntu Oneric

