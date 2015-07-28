### On laptop
$ cd HSSI<br>
$ git pull <br>
$ scp grovekit/Makefile edsion:grovekit/.

### On the Edison  (ssh edison)
**Check WiFi is working**<br>
$ ifconfig wlan0 | grep inet.addr <br> 
_If no Internet address numbers then run next line_ <br>
$ configure_edison --wifi <br>
_Pick arlguest network_<br>

$ cd grovekit <BR>
$ make clean <br>
$ make update-upm <br>

$ python led.py
 
