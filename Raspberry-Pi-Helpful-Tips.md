Tired of your Pi not freeing up memory after a process is closed?  Try this:<br>
<b>
1. su root -> type in your root password<br>
2. echo 3 > /proc/sys/vm/drop_caches<br>
</b>

Then type in 'htop' and if you haven't already installed it, well, install it.  Next, check out the amazing improvement in memory allocation!

-Robbie
