


=Networked Services=

== SSH - (remote) Secure SHell ==



==Sharing Folders==

====Locally====
 # to share folders locally use bindfs to mount a location in different places
 sudo apt-get install bindfs
 # help > https://help.ubuntu.com/community/Bindfs-SharedDirectoryLocalUsers

 # use symlinks if you want it to appear elsewhere for the other users
 # .e.g. ...
 ln -s -T /home/shared /home/username/Documents/Pictures

====Across LAN====

=====Prepare=====

 ## FIRST Ensure underlying disks are mounted at logon
 ##  - via GUI using Disks program
 # gnome-disks
 ##  - - Partition / Settings / Edit Mount Options
 ##  - - uncheck automount  |  choose UUID= option  |  edit mount point to use Label
 ##  - via CLI in /etc/fstab
 # sudo editor /etc/fstab
 ##  - - then Create the mount point and mount it
 # sudo mkdir /mnt/Label1
 # sudo mount -a

=====Choices=====
; Samba
: Heavier | Windows compatible | ??Secure?? | common | simple from client
; STFP (FTP over SSH)
: 
; NFS
: lightwight | can automount in fstab or avahi (https://wiki.archlinux.org/index.php/avahi#NFS)
: see https://help.ubuntu.com/community/SettingUpNFSHowTo
; Avahi - Giver
: Push only!

=====Share with Samba=====

 ### SAMBA ### 
 sudo apt-get install -y samba
 
 # back up original
 sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.original
 # save as master
 sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.master
 # edit master file
 sudo gnome-text-editor /etc/samba/smb.conf.master
 
 
 ### Sample shares ####
 # unauthenticated access to a share
 [ShareName]
 path = /path/to/files
 comment = my readonly guest viewable share
 # at samba version 3.6.3 the following are defaults
 available = yes
 guest ok = yes
 browsable = yes
 read only = yes
 # deprecated options
 # writable = (opposite of read only = )
 # public = (equivalent to guest ok = )
 
 # test the master file and create real conf file
 testparm -s /etc/samba/smb.conf.master && testparm -s /etc/samba/smb.conf.master | sudo tee /etc/samba/smb.conf
 # credit - http://ubuntuforums.org/showthread.php?t=1462926
 
 ### Restart services with new config ###
 sudo /etc/init.d/samba restart
 ## OR alternatively
 # sudo smbd reload
 # sudo service smbd restart

=====Access them=====

 ### NAME RESOLUTION ###
 # enable mDNS '.local' name resolution (only needed on Lubuntu, is already enabled on Ubuntu)
 # credit - http://superuser.com/a/725533
  
 sudo apt-get install -y libnss-mdns
 # this also auto-adds the mdns entries to /etc/nsswitch.conf
 # later perhaps consider the full Avihi / ZeroConf stack
 
 ### GUI Access
 # help - https://help.ubuntu.com/community/Lubuntu/PCManFM#Browse_Windows_PCs_with_Samba
 
 ### CLI Access
 # allow mounting samba / CIFS 
 sudo apt-get install -y cifs-utils
 
 ### prepare mount
 sudo mkdir -p /media/mylocalmount
 sudo mount -t cifs -o -ro //otherpc.local/sharename /media/mylocalmount

 # sync contents
 # NB this is TEST ONLY MODE with dry run
 rsync --dry-run -av --modify-window=3605 /media/mylocalmount/ /media/localdrive/localcopy/ 
 
