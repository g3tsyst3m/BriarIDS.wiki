
**<u>The software dependencies will install automatically for you when running the install scripts via the GUI.  I'd recommend doing an apt-get update and apt-get ugrade prior to running Briar so apt can grab all the latest packages</u>**<br><br>
<b><u>The Setup</b></u><br>
1. First, ssh into your PI under your preferred user (ex: 'pi' or 'root'): <b>ssh -X pi@your_pi_ip</b><br>
( the -X means X-forwarding which will forward the GUI to your computer used to access your PI. )<br>
2. Next, clone the repo! <b>git clone https://github.com/musicmancorley/BriarIDS.git</b>
3. You should now be able to run the program: <b>sudo python BriarIDS.py </b> or if running as root simply <b> python BriarIDS.py</b>.  The main menu should now be visible.<br><br>
<b><u>Understanding the Menu</b></u><br><br>
<img src="https://github.com/musicmancorley/BriarIDS/blob/master/images/suri_inst.png?raw=true">
This button will start the installation for Suricata.  The installation status can be followed by typing the following in a separate terminal: <b>tail -f /usr/local/src/install_log.log</b><br>
<img src="https://github.com/musicmancorley/BriarIDS/blob/master/images/bro_inst.png?raw=true">
This button will start the installation for Bro and the Critical-Stack-Intel-Agent.  The installation status can be followed by typing the following in a separate terminal: <b>tail -f /usr/local/src/broinstall.log</b><br>
This installation takes quite some time on the PI unit, but it is well worth the wait!  It could take up to an hour or more depending on your PI unit model.  It is assumed the user has a reasonable understanding of how Bro functions.  If I have time I will add more information on how Bro works.  For now, just know that Bro, as it applies to BriarIDS, detects malicious websites (from the intel feed you as the user will configure) using the Critical Stack agent and is simply a nice compliment solution to go alongside Suricata.  More information on how this works more specifically can be found on the WIKI here: [**Bro/Intel Agent**](https://github.com/musicmancorley/BriarIDS/wiki/Configure-Bro-and-Critical-Stack-Agent)