**<u>Setup instructions for copying LAN/WAN packets over to your Raspberry PI box using Tomato firmware</u>**

***

1. After you setup the Tomato Firmware, enable SSH and DISABLE telnet for obvious reasons
2. SSH into your Tomato Router.  You will be greeted with a friendly banner message
3. Issue the commands below accordingly to monitor your entire LAN/WAN traffic.  The commands below have been updated recently and seem to cooperate much better without hardly any noticeable slowdown with network speeds, etc:<br>
<b>/sbin/modprobe ipt_ROUTE</b><br>
<b>/usr/sbin/iptables -t mangle -A PREROUTING -j ROUTE --gw [Rpi IP address] --tee </b><br>
<b>/usr/sbin/iptables -t mangle -A POSTROUTING -j ROUTE --gw [Rpi IP address] --tee </b>

4. Watch the packets start to roll in to your IDS!  Keep in mind that this is temporary and you will need to save these iptables once you confirm they are working as expected.  They will remain until the router is rebooted.  I've included information below on how to save iptables, that way they will remain if the router is rebooted.

<b><u>Saving your IP tables</b></u>
* Navigate to Administration -> Scripts
* Select the <b>Firewall</b> tab
* From here you can paste iptables rules
  * You do NOT need to add in /usr/sbin/ when adding iptables using the GUI method.  Only when you are testing iptables directly using the console/SSH
* simply do something similar to what I've done in the image below: 
  * <img src="https://github.com/musicmancorley/BriarIDS/blob/master/images/firewall_settings.png?raw=true">
* Next, open the <b>Init</b> Tab and do what I've done in the image below:
  * <img src="https://github.com/musicmancorley/BriarIDS/blob/master/images/init_settings.png?raw=true">
* Save + Reboot to take effect

<b><u>Additional configuration options</b></u><br>

How about individual devices?  try this (192.168.1.134 is simply an example machine):<br> <b>/usr/sbin/iptables -t mangle -I PREROUTING -s 192.168.1.134/32 -j ROUTE --gw [RaspberryPI-IP-address] --tee </b>

<br>
Range of IPs:<br><b>
/usr/sbin/iptables -t mangle -A PREROUTING -m iprange --src-range 192.168.1.102-192.168.1.254 -j ROUTE -
-gw [RaspberryPI-IP-address] --tee<br>
/usr/sbin/iptables -t mangle -A POSTROUTING -m iprange --src-range 192.168.1.102-192.168.1.254 -j ROUTE -
-gw [RaspberryPI-IP-address] --tee</b><br>
that's it for now!
***

<u><b>Helpful Information:</b></u>

**Note**: VLAN2 is your WAN interface btw...
 
If you want to flush your IPTable rules simply do the following : **iptables -F -t mangle**

if you would like to remove just the iptable rules we created for your pi, do the following:<br> 
<b>iptables -n -L -t mangle --line-numbers</b><br>
Next, locate the number in the list next to your PRE and POSTROUTING entry for your raspberry pi IP.  Once you locate the number, type this: <b> iptables -t mangle -D PREROUTING [number] </b>

If you'd like to confirm they exist/deleted,
do: **iptables -L -t mangle**

More info on iptables and how to list and delete them here: <br>https://www.cyberciti.biz/faq/how-to-iptables-delete-postrouting-rule/
