Welcome to the DHT11 wiki!
http://qiita.com/setouchi/items/437e4b62e4210871496f

nodejsとnpmをインストールします。
`sudo apt-get install -y nodejs npm`

`pi@raspberrypi:~ $ sudo npm cache clean`
`pi@raspberrypi:~ $ sudo npm install n  -g`
`/usr/local/bin/n -> /usr/local/lib/node_modules/n/bin/n`
`n@2.1.7 /usr/local/lib/node_modules/n`
`pi@raspberrypi:~ $ sudo n stable`

     `install : node-v7.8.0`
       `mkdir : /usr/local/n/versions/node/7.8.0`
       `fetch : https://nodejs.org/dist/v7.8.0/node-v7.8.0-linux-armv6l.tar.gz`
`######################################################################## 100.0%`
   `installed : v7.8.0`

`pi@raspberrypi:~ $ node -v`
`v7.8.0`


`pi@raspberrypi:~ $ npm install node-dht-sensor`

`> node-dht-sensor@0.0.32 preinstall /home/pi/node_modules/.staging/node-dht-sensor-cfd4dcc2`
`> ./check-lib.sh`

`+--------------------------------------------------------------------------------+`
`| ERROR: Library BCM2835 not found!                                              |`
`| Make sure you follow instructions from http://www.airspayce.com/mikem/bcm2835/ |`
`| to install the BCM2835 library on your system first then install this addon.   |`
`+--------------------------------------------------------------------------------+`

`pi@raspberrypi:~/Downloads $ wget http://www.airspayce.com/mikem/bcm2835/bcm2835-1.52.tar.gz`
`--2017-04-28 15:19:43--  http://www.airspayce.com/mikem/bcm2835/bcm2835-1.52.tar.gz`
`Resolving www.airspayce.com (www.airspayce.com)... 192.185.48.187`
`Connecting to www.airspayce.com (www.airspayce.com)|192.185.48.187|:80... connected.`
`HTTP request sent, awaiting response... 200 OK`
`Length: 258007 (252K) [application/x-gzip]`
`Saving to: ‘bcm2835-1.52.tar.gz’`

`bcm2835-1.52.tar.gz   100%[==========================>] 251.96K   191KB/s   in 1.3s   `

`2017-04-28 15:19:45 (191 KB/s) - ‘bcm2835-1.52.tar.gz’ saved [258007/258007]`

`pi@raspberrypi:~/Downloads $ ls`
`bcm2835-1.52.tar.gz  Raspberry_Pi_Education_Manual.pdf`
`pi@raspberrypi:~/Downloads $ tar xvfz ./bcm2835-1.52.tar.gz `
`bcm2835-1.52/`
`bcm2835-1.52/configure.ac`
`bcm2835-1.52/COPYING`
`bcm2835-1.52/examples/`
`bcm2835-1.52/examples/spi/`
`bcm2835-1.52/examples/spi/spi.c`
`bcm2835-1.52/examples/input/`
`bcm2835-1.52/examples/input/input.c`
`bcm2835-1.52/examples/event/`
`bcm2835-1.52/examples/event/event.c`
`bcm2835-1.52/examples/pwm/`
`bcm2835-1.52/examples/pwm/pwm.c`
`bcm2835-1.52/examples/gpio/`
`bcm2835-1.52/examples/gpio/gpio.c`
`bcm2835-1.52/examples/blink/`
`bcm2835-1.52/examples/blink/blink.c`
`bcm2835-1.52/examples/spin/`
`bcm2835-1.52/examples/spin/spin.c`
`bcm2835-1.52/examples/i2c/`
`bcm2835-1.52/examples/i2c/i2c.c`
`bcm2835-1.52/config.guess`
`bcm2835-1.52/NEWS`
`bcm2835-1.52/depcomp`
`bcm2835-1.52/configure`
`bcm2835-1.52/aclocal.m4`
`bcm2835-1.52/compile`
`bcm2835-1.52/INSTALL`
`bcm2835-1.52/Makefile.in`
`bcm2835-1.52/missing`
`bcm2835-1.52/config.sub`
`bcm2835-1.52/Makefile.am`
`bcm2835-1.52/ChangeLog`
`bcm2835-1.52/README`
`bcm2835-1.52/install-sh`
`bcm2835-1.52/config.h.in`
`bcm2835-1.52/src/`
`bcm2835-1.52/src/test.c`
`bcm2835-1.52/src/bcm2835.h`
`bcm2835-1.52/src/bcm2835.c`
`bcm2835-1.52/src/Makefile.in`
`bcm2835-1.52/src/Makefile.am`
`bcm2835-1.52/ltmain.sh`
`bcm2835-1.52/AUTHORS`
`bcm2835-1.52/doc/`
`bcm2835-1.52/doc/Doxyfile.in`
`bcm2835-1.52/doc/Makefile.in`
`bcm2835-1.52/doc/Makefile.am`
`bcm2835-1.52/test-driver`
`pi@raspberrypi:~/Downloads $ ls`
`bcm2835-1.52  bcm2835-1.52.tar.gz  Raspberry_Pi_Education_Manual.pdf`
`pi@raspberrypi:~/Downloads $ cd bcm2835-1.52/`
`pi@raspberrypi:~/Downloads/bcm2835-1.52 $ ls`
`aclocal.m4  config.guess  configure.ac  examples    Makefile.am  README`
`AUTHORS     config.h.in   COPYING       INSTALL     Makefile.in  src`
`ChangeLog   config.sub    depcomp       install-sh  missing      test-driver`
`compile     configure     doc           ltmain.sh   NEWS`
`pi@raspberrypi:~/Downloads/bcm2835-1.52 $ ./configure `
`checking for a BSD-compatible install... /usr/bin/install -c`
`checking whether build environment is sane... yes`
`checking for a thread-safe mkdir -p... /bin/mkdir -p`
`checking for gawk... no`
`checking for mawk... mawk`
`checking whether make sets $(MAKE)... yes`
`checking whether make supports nested variables... yes`
`checking for style of include used by make... GNU`
`checking for gcc... gcc`
`checking whether the C compiler works... yes`
`checking for C compiler default output file name... a.out`
`checking for suffix of executables... `
`checking whether we are cross compiling... no`
`checking for suffix of object files... o`
`checking whether we are using the GNU C compiler... yes`
`checking whether gcc accepts -g... yes`
`checking for gcc option to accept ISO C89... none needed`
`checking whether gcc understands -c and -o together... yes`
`checking dependency style of gcc... gcc3`
`checking for clock_gettime in -lrt... yes`
`checking for doxygen... no`
`configure: WARNING: Doxygen not found - continuing without Doxygen support`
`checking for ranlib... ranlib`
`checking for gcc... (cached) gcc`
`checking whether we are using the GNU C compiler... (cached) yes`
`checking whether gcc accepts -g... (cached) yes`
`checking for gcc option to accept ISO C89... (cached) none needed`
`checking whether gcc understands -c and -o together... (cached) yes`
`checking dependency style of gcc... (cached) gcc3`
`checking that generated files are newer than configure... done`
`configure: creating ./config.status`
`config.status: creating Makefile`
`config.status: creating src/Makefile`
`config.status: creating doc/Makefile`
`config.status: creating config.h`
`config.status: executing depfiles commands`
`pi@raspberrypi:~/Downloads/bcm2835-1.52 $ make`
`make  all-recursive`
`make[1]: Entering directory '/home/pi/Downloads/bcm2835-1.52'`
`Making all in src`
`make[2]: Entering directory '/home/pi/Downloads/bcm2835-1.52/src'`
`gcc -DHAVE_CONFIG_H -I. -I..     -g -O2 -MT bcm2835.o -MD -MP -MF .deps/bcm2835.Tpo -c -o bcm2835.o bcm2835.c`
`mv -f .deps/bcm2835.Tpo .deps/bcm2835.Po`
`rm -f libbcm2835.a`
`ar cru libbcm2835.a bcm2835.o `
`ranlib libbcm2835.a`
`make[2]: Leaving directory '/home/pi/Downloads/bcm2835-1.52/src'`
`Making all in doc`
`make[2]: Entering directory '/home/pi/Downloads/bcm2835-1.52/doc'`
`make[2]: Nothing to be done for 'all'.`
`make[2]: Leaving directory '/home/pi/Downloads/bcm2835-1.52/doc'`
`make[2]: Entering directory '/home/pi/Downloads/bcm2835-1.52'`
`make[2]: Leaving directory '/home/pi/Downloads/bcm2835-1.52'`
`make[1]: Leaving directory '/home/pi/Downloads/bcm2835-1.52'`
`pi@raspberrypi:~/Downloads/bcm2835-1.52 $ sudo make check`
`Making check in src`
`make[1]: Entering directory '/home/pi/Downloads/bcm2835-1.52/src'`
`make  test`
`make[2]: Entering directory '/home/pi/Downloads/bcm2835-1.52/src'`
`gcc -DHAVE_CONFIG_H -I. -I..     -g -O2 -MT test.o -MD -MP -MF .deps/test.Tpo -c -o test.o test.c`
`mv -f .deps/test.Tpo .deps/test.Po`
`gcc  -g -O2   -o test test.o ./libbcm2835.a -lrt `
`make[2]: Leaving directory '/home/pi/Downloads/bcm2835-1.52/src'`
`make  check-TESTS`
`make[2]: Entering directory '/home/pi/Downloads/bcm2835-1.52/src'`
`make[3]: Entering directory '/home/pi/Downloads/bcm2835-1.52/src'`
`PASS: test`
`============================================================================`
`Testsuite summary for bcm2835 1.52`
`============================================================================`
`# TOTAL: 1`
`# PASS:  1`
`# SKIP:  0`
`# XFAIL: 0`
`# FAIL:  0`
`# XPASS: 0`
`# ERROR: 0`
`============================================================================`
`make[3]: Leaving directory '/home/pi/Downloads/bcm2835-1.52/src'`
`make[2]: Leaving directory '/home/pi/Downloads/bcm2835-1.52/src'`
`make[1]: Leaving directory '/home/pi/Downloads/bcm2835-1.52/src'`
`Making check in doc`
`make[1]: Entering directory '/home/pi/Downloads/bcm2835-1.52/doc'`
`make[1]: Nothing to be done for 'check'.`
`make[1]: Leaving directory '/home/pi/Downloads/bcm2835-1.52/doc'`
`make[1]: Entering directory '/home/pi/Downloads/bcm2835-1.52'`
`make[1]: Leaving directory '/home/pi/Downloads/bcm2835-1.52'`
`pi@raspberrypi:~/Downloads/bcm2835-1.52 $ sudo make install`
`Making install in src`
`make[1]: Entering directory '/home/pi/Downloads/bcm2835-1.52/src'`
`make[2]: Entering directory '/home/pi/Downloads/bcm2835-1.52/src'`
 `/bin/mkdir -p '/usr/local/lib'`
 `/usr/bin/install -c -m 644  libbcm2835.a '/usr/local/lib'`
 `( cd '/usr/local/lib' && ranlib libbcm2835.a )`
 `/bin/mkdir -p '/usr/local/include'`
 `/usr/bin/install -c -m 644 bcm2835.h '/usr/local/include'`
`make[2]: Leaving directory '/home/pi/Downloads/bcm2835-1.52/src'`
`make[1]: Leaving directory '/home/pi/Downloads/bcm2835-1.52/src'`
`Making install in doc`
`make[1]: Entering directory '/home/pi/Downloads/bcm2835-1.52/doc'`
`make[2]: Entering directory '/home/pi/Downloads/bcm2835-1.52/doc'`
`make[2]: Nothing to be done for 'install-exec-am'.`
`make[2]: Nothing to be done for 'install-data-am'.`
`make[2]: Leaving directory '/home/pi/Downloads/bcm2835-1.52/doc'`
`make[1]: Leaving directory '/home/pi/Downloads/bcm2835-1.52/doc'`
`make[1]: Entering directory '/home/pi/Downloads/bcm2835-1.52'`
`make[2]: Entering directory '/home/pi/Downloads/bcm2835-1.52'`
`make[2]: Nothing to be done for 'install-exec-am'.`
`make[2]: Nothing to be done for 'install-data-am'.`
`make[2]: Leaving directory '/home/pi/Downloads/bcm2835-1.52'`
`make[1]: Leaving directory '/home/pi/Downloads/bcm2835-1.52'`
`pi@raspberrypi:~/Downloads/bcm2835-1.52 $ `


