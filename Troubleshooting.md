==Troubleshooting==

===Computer hardware===
 # check the BIOS version
 sudo dmidecode -s bios-version

===OS Architecture===

 # Detect Processor Arch
 uname -m
 # i686 = 32-bit
 # x86_64 = 64-bit

===Shell===
 which shell and version?
 which $0 && $0 --version
 # http://wiki.ubuntu-it.org/Programmazione/LinguaggioBash

===Log Files===

logs are in
 /var/log/

if you want to force rotation then check there is a .conf file in
 /etc/logrotate.d/
and run (e.g.)
 logrotate -df /etc/logrotate.d/rsyslog
to see what would happen then
 sudo logrotate -f /etc/logrotate.d/rsyslog
to force rotation

===OS Boot Repair===
help - https://help.ubuntu.com/community/Boot-Repair
help > http://paste.ubuntu.com/1606498/

===Issues with hibernate or suspend===

 # credit - https://bugs.launchpad.net/ubuntu/+source/lubuntu-default-settings/+bug/961122
 sudo pm-hibernate

 # https://bugs.launchpad.net/ubuntu/+source/systemd-shim/+bug/1184262
 sudo gdbus call -y -d org.freedesktop.login1 -o /org/freedesktop/login1 -m org.freedesktop.login1.Manager.Suspend true

 # see also https://bugs.launchpad.net/ubuntu/+source/ubuntu-docs/+bug/1241786

some log items indicate screen driver issues - check whether on open source or proprietary drivers

===Issues after waking from hibernate or suspend===

====Network====

 
====Network download speed====

 # the fastest ubuntu mirror seems to be kent for the moment
 wget 'http://www.mirrorservice.org/sites/cdimage.ubuntu.com/cdimage/lubuntu/releases/13.10/release/lubuntu-13.10-desktop-amd64.iso' -O /dev/null
 # 400-500KB/s is reasonable over wifi, 1MB/s is possible over ethernet
 # or try germany...
 wget 'http://mirror.skylink-datacenter.de/ubuntu-releases/13.10/ubuntu-13.10-desktop-amd64.iso' -O /dev/null

 # quite a close sever for browser-based testing
 x-www-browser http://speedtest.uk.net/

== Multimedia ==

====PulseAudio====
 # Restart Audio
 # http://askubuntu.com/questions/230888/is-there-another-way-to-restart-ubuntu-12-04s-sound-system-if-pulseaudio-alsa-d 
 pulseaudio -k && sudo alsa force-reload
 # Troubleshooting help - http://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/PerfectSetup/


===Audio===
install:
 pavucontrol pulseaudio
 blueman
 (desktop icon)
 pulseaudio-module-bluetooth

 /etc/pulse/system.pa
 ### add at the end of the file
 ### Automatically redirect to newly available sinks
 load-module module-switch-on-connect

 # credit > http://ubuntuforums.org/showthread.php?t=2069124
 /etc/bluetooth/audio.conf
 AutoConnect=true

====Other Sound issues====
 pulseaudio
 # gets volume control in panel
 #  and fn key vol?
 # what about pavucontrol?
 # help > https://help.ubuntu.com/community/Lubuntu/Setup#Sound

===Webcam===

 ~/.config/guvcview/video0
 # force use of PulseAudio (sound API: 0- Portaudio  1- Pulseaudio)
 snd_api=1
 # see also - http://www.ideasonboard.org/uvc/

 # for other ideas on troubleshooting odd webcam behaviour google for
 uvcvideo quirks 

 # some systemwide settings can be changed using modprobe
 # e.g. 
 echo 'options uvcvideo quirks=2' | sudo tee -a /etc/modprobe.d/uvcvideo.conf
 # credit - http://ubuntuhandboo k.org/index.php/2013/10/disable-laptop-camera-ubuntu-13-10-saucy/

 # help - http://kylewilliams.co.za/2009/03/05/getting-the-lenovo-sl300-camera-to-work-on-linux/comment-page-1
 # see also - http://blog.gmane.org/gmane.linux.drivers.uvc.devel

sudo apt-get remove uvcdynctrl
# stops PC becoming totally unusable when 
# /var/log/uvcdynctrl-udev.log grows to fill disk
# credit > https://bugs.launchpad.net/ubuntu/+source/libwebcam/+bug/811604



==Devices==
===Printers===
====HP====
 # if HP Device Manager not in menu then
 hp-info


===Security===
==== Recover password ====

 # first boot into recovery mode, then:
 mount -rw -o remount / 
 passwd yourusername

 reboot
 # credit - http://askubuntu.com/questions/24006/how-do-i-reset-a-lost-administrative-password


====Scan for Viruses====
''gather disparate parts from around doc''

 # credit > https://help.ubuntu.com/community/ClamAV
 sudo apt-get install clamav 
 sudo freshclam

 clamscan -r -i /media/MyDrive/


 # AVG Free Linux DEB 
 # search on site and install .deb
 # credit > http://forums.avg.com/gb-en/avg-forums?sec=thread&act=show&id=218426

 sudo avgupdate

 sudo avgscan /media/MyDrive -a -H -c --ignerrors


