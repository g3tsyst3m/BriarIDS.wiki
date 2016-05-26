* <u>X11 connection rejected because of wrong authentication.  BriarIDS.py: cannot connect to X server localhost:10.0</u>
 * This is due to the <b>.Xauthority</b> file not existing in the root base directory.  
You can fix this by doing the following: **sudo cp ~/.Xauthority /root/**

Now try: **sudo python BriarIDS.py**