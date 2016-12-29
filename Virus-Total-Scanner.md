With the newly added Virus Total File extraction scanner, you have the capability of scanning .exe, .zip, and .php files to check if any malicious filetypes were downloaded on your LAN.  

Video Demo: https://youtu.be/0Q8B9atBaFs

How it works
============
While Suricata pulls in packets it simultaneously looks for files within those packets and extracts them for you.  These get placed here: <b>/var/log/suricata/files/</b>

This <b>MUST</b> be configured in the suricata.yaml file prior to using the new Virus Total Scan Feature.  Here's how to do it:

<b>sudo nano /opt/suricata/etc/suricata/suricata.yaml</b>

find this section in the config:

  - file-store:<br>
      enabled: yes       # set to yes to enable<br>
      log-dir: files    # directory to store the files<br>
      force-magic: no   # force logging magic on all stored files<br>
      force-md5: no     # force logging of md5 checksums<br>
      force-filestore: yes # force storing of all files<br>
      #waldo: file.waldo # waldo file to store the file_id across runs <br><br>

make yours look like mine.  that's it!  save and run BriarIDS to try out the new feature

