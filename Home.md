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
