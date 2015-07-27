### On laptop
$ cd HSSI<br>
$ git pull <br>
$ scp grovekit/Makefile edsion:grovekit/.

### On the Edison  (ssh edison)
**Check WiFi is working**<br>
$ ifconfig wlan0<br>
$ configure_edison --wifi <br>
Pick arlguest network<br>

$ cd grovekit <BR>
$ make clean <br>
$ make update-upm <br>

$ python led.py
 
