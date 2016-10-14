**<u>Setup instructions for copying WAN packets over to your Raspberry PI box using Tomato firmware</u>**

***

1. After you setup the Tomato, enable SSH and DISABLE telnet for obvious reasons
2. SSH into your Tomato Router.  You will be greeted with a friendly banner message
3. Issue the commands below accordingly:<br>
<b>/sbin/modprobe ipt_ROUTE</b><br>
<b>/usr/sbin/iptables -t mangle -I PREROUTING -i vlan2 -j ROUTE --gw [RaspberryPI-IP-address] --tee </b>

4. Watch the packets start to roll in to your IDS!


***

<u><b>Helpful Information:</b></u>

**Note**: VLAN2 is your WAN interface btw...
 
If you want to flush your IPTable rule we just created,
simply do a : **iptables -F -t mangle**

If you'd like to confirm they exist/deleted,
do: **iptables -L -t mangle**
