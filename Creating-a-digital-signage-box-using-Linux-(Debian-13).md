# Project Overview
This document details the steps necessary to set up and configure a digital signage system that meets the specifications to run the LibSignTool digital signage software. This can be done with any device that can run linux. We use linux in this case because it’s simple to remove all window decorations and just display the signage, along with automating tasks such as shutdown and wake. This setup guide is meant to be as hardware agnostic as possible so that it can continue to apply to future hardware used.

# Hardware and Operating system prep
Hardware chosen should be capable of video output at HD resolutions, simple graphical effects such as transitions, and have an internet connection via WiFi or Ethernet. Some devices may have access to exclusive features such as Raspberry Pi having access to CEC utilities to turn televisions on and off using HDMI commands.

For this guide we recommend Debian linux, and this guide was written using Debian 13 as an example, however another operating system may be used as long as these utilities or equivalents are available:
* Wayland
* [Cage Window Manager](https://github.com/cage-kiosk/cage)
* XWayland
* gtk-3-examples # Just used for the example systemd script, otherwise unused.
* Chromium Browser
* RTCWake
* pkill
* NetworkManager
* Sudo
* Nano
* Systemd
* Useradd
* Cron
* SSH

# Operating System Install and Setup
The goal of the setup detailed in this section is to create a platform that will be compatible and supported far into the future, It utilizes the Wayland compositor instead of X11 for this, as well as using Debian, a very well supported stable operating system.

## Operating System Install Settings
For Debian 13's installer, we do not create a root user and instead create a normal sudo user.
When it asks for network, you can use wifi but I prefer to set it up using Ethernet during setup if possible so when we configure the wifi we don't lose connection over SSH.
Make sure to pick the correct timezone during setup, as this is important when scheduling shutdown and boot times using RTCWake later.
Near the end of the install it will ask what desktop utilities to install, select only the following for the most minimal install:
* SSH server
* standard system utilities

After install is finished and the system reboots, run the following commands:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install cage chromium network-manager xwayland seatd gtk-3-examples -y
systemctl reboot
```

## Network Environment Setup

After the reboot, we need to set up network manager and wifi. We need to edit two files, first let's remove the ethernet interface from the control of ifdown so network manager can use it if needed:

`sudo nano /etc/network/interfaces`

In here, delete the section for the ethernet interface (should be something like enp4s0) if the wifi interface is also here (wlp2s0) it can also be removed, you can keep the loopback interface in here with no issues. After this is done, save and exit the file (ctrl+o & ctrl+x) 

By default, network manager randomizes the WiFi MAC address, in a business environment or when using a mac allow list for network management, this can be a hassle, so we need to edit network manager’s settings to turn this off. open the following:

`sudo nano /etc/NetworkManager/NetworkManager.conf`

We need to disable the default behavior to randomize the MAC address of the wifi radio, so in this file, add the following to the [device] section, if it does not exist, create it at the bottom of the file:
```
[device]
wifi.scan-rand-mac-address=no
```

Now save and exit the file (ctrl+o & ctrl+x). You can either restart the computer or the networking service, afterward we can set up the wifi connection if we didn't set it up during initial installation and setup, part of the reason I install network manager instead of using the Debian default is NetworkManager makes joining a wifi network with CLI a breeze, even if it's a hidden network:

First, to list current wifi connections and visible networks run `nmcli d wifi list`

This will show a list of saved WiFi networks. If the network is in use it will have an asterisk * next to that line. If there is a network here that is no longer in use or may cause problems to save it can be deleted by using `nmcli c delete ssid` Where ssid is replaced with the name of the wifi network under the SSID column. 

Once we’ve removed unused or unwanted networks, let's add the new network. In the below example, replace “ssid” with the network name of the desired wifi network, you will be prompted for the wifi password after hitting enter. These settings assume a hidden network, but just change “hidden yes” to “hidden no” if that is the case.

`nmcli dev wifi connect --ask ssid name ssid hidden yes`

For some reason with a hidden SSID in NetworkManager you may need to run this command multiple times before it detects the hidden network. If it still fails to connect or find it, check that the MAC address is on the network allow list.

## Desktop Environment Setup
It is assumed your digital signage system will boot directly to the signage, so to do this we need to create a user that will autologin at boot and launch into the Cage window manager. First lets create the user, this borrows from instructions found on the [Cage Github wiki](https://github.com/cage-kiosk/cage/wiki/Starting-Cage-on-boot-with-systemd), please see that page for further information and troubleshooting.

Create the user: `sudo useradd cage -m`

Add the user to the video and render groups
`sudo usermod -aG video,render cage`

Now add the user to PAM so it can auto-login

`sudo nano /etc/pam.d/cage`

Paste the following:

```
auth           required        pam_unix.so nullok
account        required        pam_unix.so
session        required        pam_unix.so
session        required        pam_systemd.so
```
Save and exit the file (ctrl+o, ctrl+x)

Next we want to create a system variable for the digital signage URL. This is so we can change the URL if needed in the future without needing to open a huge config file and risk breaking something else, if you don't want to do this, skip this step and just add the URL directly to the systemd file we create later.

We need to set up an environment variable that systemd can use later to load the kiosk url and also easily change it in the future. To do this, run the following commands:

```
sudo mkdir /etc/sysconfig
sudo nano /etc/sysconfig/kioskurl
```
```
KIOSK_URL=https://yourdigitalsignage.example
```
Save and exit the file (ctrl+o, ctrl+x)

Next create the systemd service for the cage-kiosk window manager: `sudo nano /etc/systemd/system/cage@.service`

The following text should be written into this file, it is very long so using SSH to copy-paste it into the file is recommended. It is largely copied from the cage wiki page on how to start using systemd, so please seek further information and troubleshooting tips there using the link provided above. I've included all the chromium launch switches I use that work well for a digital signage environment, I'll describe what they do here:
|Switch|Description|
|---|---|
|--noerrdialogs|suppresses all error dialogs|
|--disable-infobars|Prevent infobars from appearing.|
|--guest|Starts the browser in guest mode, similar to incognito, but you can specify a homepage|
|--kiosk $KIOSK_URL|Starts the browser in Kiosk mode and navigates to the url specified in the $KIOSK_URL variable|


```
# This is a system unit for launching Cage with auto-login as the
# user configured here. For this to work, wlroots must be built
# with systemd logind support.

[Unit]
Description=Cage Wayland compositor on %I
# Make sure we are started after logins are permitted. If Plymouth is
# used, we want to start when it is on its way out.
After=systemd-user-sessions.service plymouth-quit-wait.service
# Since we are part of the graphical session, make sure we are started
# before it is complete.
Before=graphical.target
# On systems without virtual consoles, do not start.
ConditionPathExists=/dev/tty0
# D-Bus is necessary for contacting logind, which is required.
Wants=dbus.socket systemd-logind.service
After=dbus.socket systemd-logind.service
# Replace any (a)getty that may have spawned, since we log in
# automatically.
Conflicts=getty@%i.service
After=getty@%i.service

[Service]
Type=simple
EnvironmentFile=/etc/sysconfig/kioskurl
# ExecStart=/usr/bin/cage /usr/bin/chromium -- --noerrdialogs --disable-infobars --guest --kiosk $KIOSK_URL
ExecStart=/usr/bin/cage /usr/bin/firefox-esr -- --private-window --kiosk file:///usr/share/doc/landing/index.html
ExecStartPost=+sh -c "tty_name='%i'; exec chvt $${tty_name#tty}"
# Lets you exit, but restarts on any failure
Restart=on-failure
SuccessExitStatus=
# Restarts Every 10 Minutes to simulate a cacheless refresh
RuntimeMaxSec=600
ExecStop=/usr/bin/pkill -TERM firefox-esr
ExecStopPost=/usr/bin/pkill -KILL firefox-esr
User=cage
KillUserProcesses=yes
# Log this user with utmp, letting it show up with commands 'w' and
# 'who'. This is needed since we replace (a)getty.
UtmpIdentifier=%I
UtmpMode=user
# A virtual terminal is needed.
TTYPath=/dev/%I
TTYReset=yes
TTYVHangup=yes
TTYVTDisallocate=yes
# Fail to start if not controlling the virtual terminal.
StandardInput=tty-fail

# Set up a full (custom) user session for the user, required by Cage.
PAMName=cage

[Install]
WantedBy=graphical.target
# Alias=display-manager.service #comment out on debian 13 to prevent errors
DefaultInstance=tty7
```
Save and exit the file (ctrl+o, ctrl+x)

**IMPORTANT NOTE BEFORE CONTINUING:** The following steps replace the default TTY shell with the digital signage interface. After running these commands and rebooting or starting this systemd service, the only way to get back to a shell directly will be to exit chromium (ctrl+w) and then change the TTY shell (ctrl+alt+F1-F6)

Enable the service file we just created and change systemd’s default target to the display target

```bash
sudo systemctl enable cage@tty7.service
sudo systemctl set-default graphical.target
```

## Configure Sleep/Shutdown Schedule
Currently we use rtcwake, a system utility that comes on the system to use the realtime clock to put the computer in deep sleep and then wake the computer after a set amount of time and cron, a built-in scheduling system to run commands at scheduled times.

Open the cron file:`sudo nano /etc/crontab`

Append the following to the bottom of the file, the first line kills the browser and sets the device to S5 sleep at 9:30 PM Monday through Thursday, then wake the next day at 7:30 AM. The second line does the same as the second except it starts at 7:00 PM Friday through Sunday. rtcwake times are calculated in seconds, if opening hours are changed, these hours must be adjusted. Also initially rtcwake wasn’t obeying DST, so the shutdown and wake times take that into account, if this is no longer the case these times can be adjusted. Adjust your scheduled times as needed.
```
30 21	* * 1-4 root	pkill -o chromium & rtcwake -m off -s 36000
00 19	* * 5-7 root	pkill -o chromium & rtcwake -m off -s 45000
```
Save & exit (Ctrl+O to save, Ctrl+X to exit), Reboot the machine to put the cron job into effect and start the digital signage

# Optional Steps
Here are some optional steps you can take depending on your hardware

## Troubleshooting Cage
If cage or chromium is crashing, you can add these lines under the `[Service]` section of the .service file we made to output any error logs to a file for troubleshooting.
```
StandardOutput=file:/var/log/cage.log
StandardError=file:/var/log/cage_err.log
```
afterward, save and repeat the steps that caused the errors, then review the logs. If the error occurs above cage, or the service fails to execute, there won't be a log and you'll have to look into the system journal or another log.

A useful tip is getting a rolling log of errors:
```
less +F /var/log/cage.log
```
and for doing this with systemd errors: `journalctl -f`

## Using Firefox Instead
I’ve been experimenting with using firefox, which had lots of issues on Gallium, but seems better on Debian, but not defaulting to it for now.
First, install Firefox (only ESR is available on Debian)
```
sudo apt update && sudo apt install firefox-esr -y
```
Now modify cage@tty7.service like so:
```
[Service]
Type=simple
EnvironmentFile=/etc/sysconfig/kioskurl
ExecStart=/usr/bin/cage /usr/bin/firefox-esr -- --private-window --kiosk $KIOSK_URL
```
You will also need to update the cron to stop firefox instead of chromium too.
```
30 21	* * 1-4 root	pkill -o firefox-esr & rtcwake -m off -s 36000
00 19	* * 5-7 root	pkill -o firefox-esr & rtcwake -m off -s 45000
```

## Buffer/Loading Page
Some of the chromeboxes are slow to connect to wifi, and if they aren’t connected by the time firefox loads, you might just get an error. To prevent this, we can add a local loading page and send the sign over once they are connected. ([credit to this topic](https://superuser.com/questions/1870479/auto-refresh-firefox-kiosk-if-unable-to-connect))
Create the local HTML/CSS
```
sudo mkdir /usr/share/doc/landing && sudo nano /usr/share/doc/landing/index.html
```
Paste in the following:
```
<!DOCTYPE html>
<html>
<head>
    <title>Connecting...</title>
    <script>
        function checkServerStatus() {
            const server = "https://yourdigitalsignage.example";
            const slideshow ="/slideshows"
            const img = new Image();
            img.onload = () => {
                // Redirect when the server is online
                window.location.href = server + slideshow;
            };
            img.onerror = () => {
                // Not online yet.  Try again in 3s
                setTimeout(checkServerStatus, 3000);
            };
            // Load arbitrary small file (with timestamp to prevent caching)
            img.src = server + "/favicon.ico?_=" + new Date().getTime();
        }

        // Start checking server status when the page loads
        window.onload = checkServerStatus;
    </script>
</head>
<body>
  <h1>Connecting</h1>
  Please wait while we try to connect.
</body>
</html>
```
replacing the "server" variable in the javascript and modifying the "slideshow" variable as needed to point to the correct digital signage page.

Please Note, the destination URL will no longer be set by the same variable, and is instead set by “slideshow” in this document, so you need modify cage@tty7.service like so:
```
[Service]
Type=simple
ExecStart=/usr/bin/cage /usr/bin/firefox-esr -- --private-window --guest --kiosk file:///usr/share/doc/landing/index.html
```

## Turn off TV with Raspberry Pi
Raspberry Pi includes a CEC control module, as a result they can control CEC compatible devices in fun and interesting ways, such as turning the TV it's connected to off automatically when it shuts down. You can also configure the TV to turn on all CEC connected devices when it turns on to boot the Pi using the TV the next day! To do this just add something similar to the following to the cron:

```
45 20	* * 1-4 root	pkill -o chromium & echo standby 0 | cec-client -s -d 1 & shutdown -h
45 17	* * 5-7 root	pkill -o chromium & echo standby 0 | cec-client -s -d 1 & shutdown -h
```



