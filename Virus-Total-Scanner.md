With the newly added Virus Total File extraction scanner, you have the capability of scanning .exe, .zip, and .php files to check if any malicious filetypes were downloaded on your LAN.  

Video Demo: https://youtu.be/0Q8B9atBaFs

How it works
============
While Suricata pulls in packets it simultaneously looks for files within those packets and extracts them for you.  These get placed here: <b>/var/log/suricata/files/</b>

This <b>MUST</b> be configured in the suricata.yaml file prior to using the new Virus Total Scan Feature.  Here's how to enable it:

<b>sudo nano /opt/suricata/etc/suricata/suricata.yaml</b>

find this section in the config:

  - file-store:<br>
      enabled: yes       # set to yes to enable<br>
      log-dir: files    # directory to store the files<br>
      force-magic: no   # force logging magic on all stored files<br>
      force-md5: no     # force logging of md5 checksums<br>
      force-filestore: yes # force storing of all files<br>
      #waldo: file.waldo # waldo file to store the file_id across runs <br><br>

make yours look like my config above  
<hr>
If you would like alerts for each time a file is extracted, feel free to add the rule itself into Suricata's rules folder:

<b>sudo nano /opt/suricata/etc/suricata/rules/files.rules</b><br> 
alert http any any -> any any (msg:"FILE store all"; filestore; sid:1; rev:1;)

save the newly created rule and that's it!  Run BriarIDS to try out the new feature

