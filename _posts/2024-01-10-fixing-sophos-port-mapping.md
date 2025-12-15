---
title:	Fixing Sophos Port Mapping with a Home License on XG Hardware
date:	2024-01-10 12:03:00 +1000
excerpt_separator: "<!--more-->"
tags:
  - Sophos
  - Home Lab
---
As a home lab nerd, I have been using the free Sophos XG Home Edition firewall for several years. Initially, this was a VM on an ESXi box until I discovered you could install the software version onto an actual Sophos XG hardware appliance and continue to use the free home license. I acquired an XG125 Rev1 and after some forum diving I got it to work - hooray! 

Fast forward a few years and now my 7-year-old second-hand hardware appliance was struggling with the latest SFOS 19 and becoming prone to an occasional outage. 

After a little research, and despite knowing people had issues with the port mapping, I decided I would aim for a Sophos XG135 Rev3. I set up my eBay alerts and to my delight, a week later I scored a very well-priced appliance!

## The Port Problem

[As the forums had warned](https://community.sophos.com/sophos-xg-firewall/f/discussions/118641/xg-v18-home-version-on-xg135-port1-is-mapped-to-hardware-port-5){:target="_blank"}, when the software version of XG is installed on the physical appliance, the network interfaces map in a different order to the port labels on the physical device. What was physically labelled as Port5 on the device was actually mapped to Port1 in the software.

Hold up - does this actually matter? NO! All nine ports work just fine - just in a funky order.
Who cares! Well, unfortunately, I’m one of those people who doesn’t like odd numbers when changing the volume on the TV, so challenge accepted!

## Information Gathering

First, you will need to connect to the console by following this simple KB: [Sophos Firewall: Set up a serial connection with a console cable](https://support.sophos.com/support/s/article/KB-000035769?language=en_US){:target="_blank"}.

Once connected, select options `5` and then `3` to get into the Advanced Shell.

To get a list of the hardware interfaces and their MAC addresses, run `ifconfig -a | grep HW` and copy the output into a code editor.

You can then use `ethtool -p Port1` to flash the LED on each physical port and determine how they *should* be mapped. 

You should now have all the required the recorded like so.

```
Port1     Link encap:Ethernet  HWaddr 7C:5A:XX:XX:XX:C9  - Actual Port 5
Port2     Link encap:Ethernet  HWaddr 7C:5A:XX:XX:XX:CA  - Actual Port 6
... and so on
```

## Preparing your UDEV rule file

Okay, I know what you're thinking.. copy pasta from the interwebs:

> udev allows for rules that specify what name is given to a device, regardless of which port it is plugged into. For example, a rule to always mount a hard drive with manufacturer "iRiver" and device code "ABC" as /dev/iriver is possible.

Bingo! This is what we need. This required a lot of reading, so I'm not going to try and poorly explain it. But it's like any config file with a syntax for operations. There is plenty of quality content about udev if you would like to understand it more.

Using a code editor you will need to prepare a file that maps the MAC address of each port to your desired port NAME using the template below:

```
#Port1
SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="7c:5a:xx:xx:xx:c5", ATTR{type}=="1", KERNEL=="eth*", NAME="Port1"
#Port2
SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="7c:5a:xx:xx:xx:c6", ATTR{type}=="1", KERNEL=="eth*", NAME="Port2"
... and so on
```

**Syntax Warnings:**
The MAC Address will need to be converted from capital letters to lowercase letters!
Each rule and comment must be on its own line.
{: .notice--warning}

## Creating the UDEV rule

Sophos mounts the file system as read-only, so you will need to run `mount -o remount, rw /` to make the file system writable.

Next, we need to create the rule file and insert our rules into it. You will need to use `vi` so I will be explicit with the commands here:

1. `vi /etc/udev/rules.d/76-persistent-net.rules`
2. Enter insert mode by pressing `i`
3. Copy and paste the content from the file we created earlier
4. Exit insert mode by pressing `ESC`
5. Type `:wq` and hit `enter`

If you didn't see any errors, confirm the file contents have been written correctly with `cat /etc/udev/rules.d/76-persistent-net.rules` .

If everything is looking good, run `shutdown -r now` restart your Sophos.

#### Confirm everything is working

Once your Sophos has rebooted you can log into the Web interface and check the MAC addresses against the rules file you created earlier or log into the console again and flash the port LEDs using the port NAME you set.

## Will this break?

Short answer - I don't know 🤷 

TODO I have tested a few updates and my udev rule ????. Specifically, I installed XXXX, upgraded to XXXX and again to XXXX. This is by no means a guarantee and I hope it goes without saying - don't bother the nice folk at Sophos for support if this breaks.

Happy [r/HomeLab](https://www.reddit.com/r/homelab/){:target="_blank"} people! 🤠
