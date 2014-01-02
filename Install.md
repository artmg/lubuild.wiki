
==Manual bits==
after running the application install scripts, there are some configs that can be easier by hand

===Additional disk drives===
To automount additional drives use the GUI to add the entries to /etc/fstab...
 sudo gnome-disks
* Select the specific partitions you want to automount
** click the Settings icon
** choose Mount Options
** turn "Auto Mount" OFF
** ensure Mount at Startup is checked
** Mount Point = /media/DISKLABEL
