**The crude layout below is how I have this configured for my personal deployment:**
<img src="https://github.com/musicmancorley/BriarIDS/blob/master/images/deployimage.png?raw=true">

This will capture information from outside attacks (portscans, web server attacks, etc) against your public IP and also capture internal/INBOUND attacks involving your raspberry pi's internal eth0 IP address.  It will also capture OUTBOUND suspicious activity logged by your internal home network machines/devices.

I have a cable modem in bridge mode so the ISP connection passes through my modem and is managed by my tomato wifi router instead (linksys e1200).  Briar, via suricata, will copy/tee the packets sent to your WAN interface and forward them to your suricata listening interface (eth0).  This is assuming your tomato configuration is setup according to the instructions on this wiki page: https://github.com/musicmancorley/BriarIDS/wiki/Tomato-config-instructions-setup
