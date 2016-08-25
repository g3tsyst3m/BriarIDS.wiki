###<u>What you'll need to get this up and running:</u>

Hardware Dependencies
=====================
* **A Raspberry PI unit B model or better (preferably something with more than 256 MB of RAM).  You can try the model A if that's all you could manage to get your hands on, but it will be very sluggish.**  
 * https://thepihut.com/search?type=product&q=b
* **At least a 16 Gig SDCARD**
 * http://www.amazon.com/s/ref=nb_sb_noss?url=search-alias%3Daps&field-keywords=sd+card+&rh=i%3Aaps%2Ck%3Asd+card+
* **An ethernet cable and 1 NIC port (Raspberry Pi B unit comes with this NIC requirement)**
  * Contrary to the conventional standard of using two nics, one for monitoring and one for management, you really only need one NIC.  
* **A Tomato Supported Router.**
 * http://tomato.groov.pl/?page_id=69
* **A computer with an SDCard slot or a USB SDCard to write the Raspbian OS image**
 * http://www.amazon.com/IOGEAR-MicroSD-Reader-Writer-GFR204SD/dp/B0046TJG1U
* **Raspbian OS**
 * https://www.raspberrypi.org/downloads/raspbian/

Software Dependencies
============================================
**I've tried including all the dependencies in the install scripts themselves.  Let me know if I missed something**

* You can use ssh -X for x forwarding OR the Xming software package for forwarding the GUI that gets displayed on the PI over to your main computer
 * https://sourceforge.net/projects/xming/