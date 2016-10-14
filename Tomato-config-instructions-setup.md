**<u>Setup instructions for copying WAN packets over to your Raspberry PI box using Tomato firmware</u>**

***

1. After you setup the Tomato, enable SSH and DISABLE telnet for obvious reasons
2. SSH into your Tomato Router.  You will be greeted with a friendly banner message
3. Issue the commands below accordingly:<br>
<b>/sbin/modprobe ipt_ROUTE</b><br>
<b>/usr/sbin/iptables -t mangle -I PREROUTING -i vlan2 -j ROUTE --gw [RaspberryPI-IP-address] --tee </b>

4. Watch the packets start to roll in to your IDS!

<b><u>Additional configuration options</b></u><br>
If you would like to monitor your entire LAN including ALL outbound and inbound connections from all devices (REALLY slows down network), then do the following (assuming your lan IP is 192.168.1.1/24):<br> <b>/usr/sbin/iptables -t mangle -I PREROUTING -s 192.168.1.1/24 -j ROUTE --gw [RaspberryPI-IP-address] --tee </b>

How about individual devices?  try this (192.168.1.134 is simply an example machine):<br> <b>/usr/sbin/iptables -t mangle -I PREROUTING -s 192.168.1.134/32 -j ROUTE --gw [RaspberryPI-IP-address] --tee </b>

that's it for now!
***

<u><b>Helpful Information:</b></u>

**Note**: VLAN2 is your WAN interface btw...
 
If you want to flush your IPTable rule we just created,
simply do a : **iptables -F -t mangle**

If you'd like to confirm they exist/deleted,
do: **iptables -L -t mangle**
