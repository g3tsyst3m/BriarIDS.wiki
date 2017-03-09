* <u>X11 connection rejected because of wrong authentication.  BriarIDS.py: cannot connect to X server localhost:10.0</u>
 * This is due to the <b>.Xauthority</b> file not existing in the root base directory.  
You can fix this by doing the following as user 'pi': **sudo cp ~/.Xauthority /root/** <br>
or issuing the following command as user: 'root'<br>
**xauth merge /home/pi/.Xauthority**<br><br>
<b><u>
Update 1/7/2017:  The .Xauthority process is now automated (for Raspbian) in the current build of BriarIDS and no longer needs to be manually applied.  At the time of this writing (3/9/2017), you will receive an .Xauthority error for DietPI but Briar GUI still loads.  Simply ignore until I get that corrected. Thx 
</b></u><br><br>
<b>Lib-Canberra-GTK errors?<br></b>
try this: <b>sudo apt-get install libcanberra-gtk* -y </b>
<hr>
<b>For those that have opted to install Snorby and it is not displaying captured logs...</b>

make sure Barnyard is running:

sudo barnyard2 -c /opt/suricata/etc/suricata/barnyard2.conf -d /var/log/suricata -f unified2.alert -w /var/log/suricata/suricata.waldo -D