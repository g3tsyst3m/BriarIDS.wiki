Here's the video: https://www.youtube.com/watch?v=z_YuNLC1r6w

<b>ok, let's first start bro like so:</b><br>
pi@raspberrypi:/opt/nsm/bro/bin $ sudo ./broctl

Welcome to BroControl 1.5

Type "help" for help.

[BroControl] > start

starting bro ...

(bro still initializing)

[BroControl] > status

Name         Type       Host          Status    Pid    Started

bro          standalone localhost     running   4062   10 Dec 18:18:20

[BroControl] > 

Ok, now in another terminal go here: /opt/nsm/bro/logs/current<br>
do the 'ls' command and you should see something similar to the following:<br>
pi@raspberrypi:/opt/nsm/bro/logs/current $ ls

communication.log  conn.log  dns.log  loaded_scripts.log  packet_filter.log  stats.log  stderr.log  stdout.log 

now, I will test the malwaredomains intel collection feed by browsing to a known malware domain using the 'curl' command, like so:

<b>curl airtyrant.com<b>

Now, let's check out our updated files bro has produced:

pi@raspberrypi:/opt/nsm/bro/logs/current $ curl airtyrant.com

<html><head></head><body><!-- vbe --></body></html>pi@raspberrypi:/opt/nsm/bro/logs/current $ 

pi@raspberrypi:/opt/nsm/bro/logs/current $ ls

communication.log  dns.log    http.log   known_hosts.log     packet_filter.log  stats.log   stdout.log<br>
conn.log           files.log  <b>intel.log</b>  loaded_scripts.log  software.log       stderr.log  weird.log<br>

Do you see the intel log?  That's the one we are looking for!  Let's see what it found:

pi@raspberrypi:/opt/nsm/bro/logs/current $ cat intel.log 

fields	ts	uid	id.orig_h	id.orig_p	id.resp_h	id.resp_p	seen.indicator	<br>seen.indicator_type	seen.where	seen.node	matched	sources	fuid	file_mime_type	file_desc<br>
types	time	string	addr	port	addr	port	string	enum	enum	string	set[enum]	<br>set[string]	string	string	string<br>
1481394307.592553	CJQQix2EyNU38rB1kk	192.168.1.128	49989	192.168.1.1	53	<b>airtyrant.com</b>	<br>Intel::DOMAIN	DNS::IN_REQUEST	bro	Intel::DOMAIN	from http://mirror1.malwaredomains.com/files/domains.txt\x2cmalicious via intel.criticalstack.com	-	--<br>

Looks like our intel agent is working as expected.  I browsed to this site using 'curl' on the Pi unit itself.  Now, I can do the same on any machine on my network and see if someone else browsed to this site by doing the following on my tomato router, as it would pertain to my particular ip range:

root@unknown:/tmp/home/root# /sbin/modprobe ipt_ROUTE<br>
root@unknown:/tmp/home/root# /usr/sbin/iptables -t mangle -I PREROUTING -s 192.168.1.1/24 -j ROUTE --gw 192.168.1.128 --tee<br>

Let's see it in action shall we?  I'll browse to this site on my iPhone and see if Bro notices:

pi@raspberrypi:/opt/nsm/bro/logs/current $ cat intel.log

1481394307.912595	CnK07Z1Oz42LGsLA0a	192.168.1.128	55522	141.8.226.14	80	airtyrant.com<br>	Intel::DOMAIN	HTTP::IN_HOST_HEADER	bro	Intel::DOMAIN	from http://mirror1.malwaredomains.com/files/domains.txt\x2cmalicious via intel.criticalstack.com	--	-
1481394780.602596	CDd8rH2XW3TF9aBwFk	<b>192.168.1.103</b>	53372	141.8.226.14	80	airtyrant.com<br>	Intel::DOMAIN	HTTP::IN_HOST_HEADER	bro	Intel::DOMAIN	from http://mirror1.malwaredomains.com/files/domains.txt\x2cmalicious via intel.criticalstack.com	--	-

Yep, looks like it got it.  My tomato router tee'd or forwarded a copy of my iphone's packet to the raspberry pi.

the iPhone IP address was: 192.168.1.103 and we can see it did in fact capture that packet trying to browse to the malicious domain

There you have it.  That's it for now.  If you have any more questions feel free to email me or create an issue request

thanks as always

~Robbie