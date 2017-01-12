<b>It is assumed the user has a basic understanding of how Bro and Suricata function, so I will not be going into much detail concerning the inner workings of both products.  I will gladly offer up some helpful config tips on getting Bro and the Critical-Stack agent up and running successfully and monitoring your network traffic</b>

Before doing anything below, please be sure to browse to the URL below and sign up for a free account so you can use Critical Stack's Intel security feeds with Bro: https://intel.criticalstack.com/user/sign_up
<br>Next, Login to your account at https://intel.criticalstack.com and copy your API key.  You will need this at the end of the bro installation

<b><center><h3>UPDATE!!!</b></h3><hr>
A good deal of this information below, if not all of it, has now been automated as of <b>1/12/2017</b> within the BriarIDS menu
</center><br><hr><br>
All that is required for configuring Bro is to simply edit your node.cfg and networks.cfg files accordingly.  Finally, browse to your broctl binary located here: <b>/opt/nsm/bro/bin/broctl</b> and type in <b>sudo ./broctl</b><br>
Next, type <b>deploy</b> and hit [enter]<br>
<b>My node.cfg is wlan0 for the interface and as for networks.cfg, I added in my public ip with a /32 at the end, like so: 1.1.1.1/32</b> and kept defaults for everything else.<br>
<hr>
<b><u>Configuration steps for Critical Stack Agent Below</b></u><br>
1. Once the bro installation has installed the critical stack agent and you have entered your API key, we should tell the critical-stack agent where our bro bin files are located.  Issue the following commands:<br><b>
sudo -u critical-stack critical-stack-intel config --set bro.include.path=/opt/nsm/bro/share/bro/site/local.bro<br>
sudo -u critical-stack critical-stack-intel config --set bro.broctl.path=/opt/nsm/bro/bin/broctl<br>
sudo -u critical-stack critical-stack-intel config --set bro.path=/opt/nsm/bro/bin/bro</b><br>
2. Next, change some permissions on your critical-stack directory and it's sudoers file:<br>
<b>sudo chmod -R 777 /opt/nsm/bro/share/bro/site/local.bro<br>
sudo chown critical-stack:critical-stack /etc/sudoers.d/99-critical-stack</b><br>
3. Issue a pull request:<br>
<b>sudo -u critical-stack critical-stack-intel pull</b><br>
<b>Your debugging information should look similar to mine below after this command completes</b><br><br>
critical-stack 16:42:06 [ERROR] Unable to change permissions for: /opt/nsm/bro/share/bro/site/local.bro (you can ignore this)<br>
critical-stack 16:42:06 [ERROR] Unable to change change owner for: /opt/nsm/bro/share/bro/site/local.bro (you can ignore this)<br>
critical-stack 16:42:06 [INFO] Pulling feed list from the Intel Marketplace. <br>
critical-stack 16:42:06 [INFO] Downloading feed information. Run with the `--debug` flag for more information.<br>
2 / 2 <br> [==============================================================================================================================================================================================] 100.00 % 14s<br>
critical-stack 16:42:20 [INFO] Creating master file: master-public.bro.dat. Please wait.<br>
critical-stack 16:42:22 [INFO] Master file created successfully.<br>
critical-stack 16:42:24 [INFO] Checking bro configuration files.<br>
critical-stack 16:42:24 [INFO] <b>Intel include successfully added.</b> (Once you see this message your installation/configuration is complete)<br>
critical-stack 16:42:24 [WARN] --- RESTART NOTICE ---<br>
critical-stack 16:42:24 [WARN] You need to restart bro for changes to take effect.<br>
critical-stack 16:42:24 [INFO] 	* sudo broctl check<br>
critical-stack 16:42:24 [INFO] 	* sudo broctl install<br>
critical-stack 16:42:24 [INFO] 	* sudo broctl restart<br>
critical-stack 16:42:24 [INFO] For automatic restarts run: `critical-stack-intel config --set bro.restart=true`<br>
critical-stack 16:42:24 [INFO] Intel files located at: /opt/critical-stack/frameworks/intel<br>
critical-stack 16:42:24 [INFO] API Requests Remaining: 994 of 1000/minute<br><br>

4. Lastly, change the sudoers file back to root ownership<br><b>
sudo chown root:root /etc/sudoers.d/99-critical-stack</b><br>
