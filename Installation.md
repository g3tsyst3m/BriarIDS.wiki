
**<u>After installing the initial apt software dependencies you can give BriarIDS a try.</u>**

1. First, ssh into your PI: ssh pi@your_pi_ip -X
 * the -X means X-forwarding which will forward the GUI to your computer used to access your PI.
2. Needs to be run as root user or using sudo
2. type: <br>sudo cp ../.Xauthority /root/<br>
         sudo python BriarIDS.py
3. The rest should be fairly straight forward