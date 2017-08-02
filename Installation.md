
**UPDATE 7/31/2017:** <br> I have received generous support from Tyler Ebel in forking BriarIDS and adding in support for pip install functionality.  From now on, this project will be available for installation via python pip, and will be the recommended installation route.<br>
Either myself or Tyler will be including all the necessary instructions below on how to install BriarIDS via python pip 

**<u>The software dependencies will install automatically for you when running the install scripts via the GUI.  I'd recommend doing an apt-get update and apt-get upgrade prior to running Briar so apt can grab all the latest packages</u>**<br><br>
<b><u>The Setup</b></u><br>
1. First, ssh into your PI under your preferred user (ex: 'pi' or 'root'): <b>ssh -X pi@your_pi_ip</b><br>
( the -X means X-forwarding which will forward the GUI to your computer used to access your PI. )<br>
2. Now, install pip: <b>sudo apt-get install python-pip</b> (should be on raspi by default)<br>
3. Next, clone the repo! <b>git clone [https://github.com/musicmancorley/BriarIDS.git](https://github.com/musicmancorley/BriarIDS.git)</b>
4. Now, cd into the directory: <b>cd BriarIDS</b>
5. <b>sudo python setup.py install</b><br>

That's all there is to it!  You should now be able to run the program anywhere in your terminal by simply typing in:<b> briar</b><br>
The main GUI menu should now be visible<br>
<b>NOTE:</b><br> For users of the original briar interface, you may still run briar via the traditional method by browsing to the briarids subfolder and running  <b>sudo python briar_ids.py </b> or if running as root simply <b> python briar_ids.py</b>.  <br><br>

<b><u>Understanding the Menu</b></u><br><br>
<img src="https://github.com/musicmancorley/BriarIDS/blob/master/images/suri_inst.png?raw=true">
This button will start the installation for Suricata.  The installation status can be followed by typing the following in a separate terminal: <b>tail -f /usr/local/src/install_log.log</b><br>
<img src="https://github.com/musicmancorley/BriarIDS/blob/master/images/bro_inst.png?raw=true">
This button will bring up a menu in your terminal that will help guide you in your Bro installation needs.  To install Bro, simply choose the first option in the menu.  You can also configure the Critical-Stack-Intel-Agent after your Bro installation completes (Bro installation will install critical-stack-agent for you).  The installation status can be followed by typing the following in a separate terminal: <b>tail -f /usr/local/src/broinstall.log</b><br>
This installation takes quite some time on the PI unit, but it is well worth the wait!  It could take up to an hour or more depending on your PI unit model.  It is assumed the user has a reasonable understanding of how Bro functions.  If I have time I will add more information on how Bro works.  For now, just know that Bro, as it applies to BriarIDS, detects malicious websites (from the intel feed you as the user will configure) using the Critical Stack agent and is simply a nice compliment solution to go alongside Suricata.<br>

More information on how this works more specifically can be found on the [HERE](https://github.com/musicmancorley/BriarIDS/wiki/Configure-Bro-and-Critical-Stack-Agent)<br>

<img src="https://github.com/musicmancorley/BriarIDS/blob/master/images/suri_run.png?raw=true">
This button will start an instance of Suricata for you, using the monitoring interface you selected in the dropdown menu.  <br>

<img src="https://github.com/musicmancorley/BriarIDS/blob/master/images/wan_conf.png?raw=true">
This button will add your public IP to Suricata so that packets captured PRIOR to being Nat'ted will be logged.  This is extremely handy for catching reconnaissance scans such as NMAP performed outside of your network. <br>


<img src="https://github.com/musicmancorley/BriarIDS/blob/master/images/vir_tot.png?raw=true">
This button will allow the user to try an experimental feature I am working on which allows virustotal to scan captured packets that contain files and determine whether or not the file(s) is determined to be malicious, according to VirusTotal.  

More information about this feature can be found [HERE](https://github.com/musicmancorley/BriarIDS/wiki/Virus-Total-Scanner) <br><br>

<b><u>Setting up your network TAP</b></u><br><br>

This portion of the installation is critical, as you will only capture packets from your raspberry PI if you don't do this.  Basically, you need some way of collecting the packets from your network and copying them to your PI's monitoring interface.  To do this, I use already available resources here at my house, a linksys router that supports Tomato firmware.  Go [HERE](http://tomato.groov.pl/download/K26RT-N/build5x-124-EN/Linksys%20E-series/) to search for your specific router model firmware.  Once downloaded, go [HERE](https://learntomato.com/how-to-flash-a-router-tomato-firmware-shibby-mod/) to learn how to install it.<br><br>

Finally, you need to configure your Tomato router's IPTABLES to copy packets to your PI unit.  I've included detailed steps to achieve this [HERE](https://github.com/musicmancorley/BriarIDS/wiki/Tomato-config-instructions-setup).





