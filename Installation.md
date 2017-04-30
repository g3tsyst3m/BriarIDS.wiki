
**<u>The software dependencies will install automatically for you when running the install scripts via the GUI.  I'd recommend doing an apt-get update and apt-get ugrade prior to running Briar so apt can grab all the latest packages</u>**

1. First, ssh into your PI: <b>ssh -X pi@your_pi_ip</b><br>
( the -X means X-forwarding which will forward the GUI to your computer used to access your PI. )<br>
2. Next, clone the repo! <b>git clone https://github.com/musicmancorley/BriarIDS.git</b>
3. You should now be able to run using sudo: <b>sudo python BriarIDS.py </b>and the menu should also be visible.<br>  
6. Once you start the suricata install, an install script can be followed by typing the following in a separate terminal: <b>tail -f /usr/local/src/install_log.log</b>