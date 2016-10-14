* <u>X11 connection rejected because of wrong authentication.  BriarIDS.py: cannot connect to X server localhost:10.0</u>
 * This is due to the <b>.Xauthority</b> file not existing in the root base directory.  
You can fix this by doing the following: **sudo cp ~/.Xauthority /root/**

Now try: **sudo python BriarIDS.py**
<hr>
<u><b>If you happen to get something similar to the error messages below, its not a big deal...</u></b>  

26/5/2016 -- 21:19:31 - <Error> - [ERRCODE: SC_ERR_UNDEFINED_VAR(101)] - Variable "AIM_SERVERS" is not defined in configuration file  

26/5/2016 -- 21:19:31 - <Error> - [ERRCODE: SC_ERR_INVALID_SIGNATURE(39)] - error parsing signature "alert tcp $AIM_SERVERS any -> $HOME_NET any (msg:"GPL CHAT AIM receive message"; flow:to_client; content:"*|02|"; depth:2; content:"|00 04 00 07|"; depth:4; offset:6; classtype:policy-violation; sid:2101633; rev:7;)" from file /opt/suricata/etc/suricata/rules/emerging-chat.rules at line 155  

26/5/2016 -- 21:19:31 - <Error> - [ERRCODE: SC_ERR_UNDEFINED_VAR(101)] - Variable "AIM_SERVERS" is not defined in configuration file  
<hr>
**You can fix this and other similar errors like it by simply adding in the $AIM_SERVERS,etc global variable in '/opt/suricata/etc/suricata/suricata.yaml'**

<b>If you've installed Snorby yourself and it is not displaying captured logs...</b>

make sure Barnyard is running:

sudo barnyard2 -c /opt/suricata/etc/suricata/barnyard2.conf -d /var/log/suricata -f unified2.alert -w /var/log/suricata/suricata.waldo -D