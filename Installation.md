
**<u>The software dependencies will install automatically for you when running the install scripts via the GUI.  I'd recommend doing an apt-get update and apt-get ugrade prior to running Briar so apt can grab all the latest packages</u>**

1. Clone the repo! git clone https://github.com/musicmancorley/BriarIDS.git
2. Next, ssh into your PI: ssh pi@your_pi_ip -X
 * the -X means X-forwarding which will forward the GUI to your computer used to access your PI.
3. Needs to be run as root user or using sudo
4. type: <br>sudo cp ../.Xauthority /root/<br>
         sudo python BriarIDS.py
5. The rest should be fairly straight forward