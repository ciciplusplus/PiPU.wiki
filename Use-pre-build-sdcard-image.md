If you're not up to the compiling from sources, you can use pre-build sdcard image, but this requires some configuration to work properly.

This page assume that you've already build a "NES DOOM" cartridge and have admin rights on your PC to run Mapnes server.

### 0. [Windows only] Open server port (on your PC)

This will add a rule for Windows firewall, so your server become visible in your local network.

Run `cmd` as Administrator (Right click -> "Run as administrator") and execute:

```
netsh firewall add portopening TCP 5000 "Mapnes"
netsh advfirewall firewall add rule name="Mapnes TCP Port 5000" dir=in action=allow protocol=TCP localport=5000
netsh advfirewall firewall add rule name="Mapnes TCP Port 5000" dir=out action=allow protocol=TCP localport=5000
```

### 1. Get your IP address (on your PC)

Also, run command below in terminal/command line and remember your IP in local network (in the form of 192.168.x.x)

* Ubuntu: `ifconfig`
* Windows: `ipconfig`

### 2. Run server (on your PC)

Follow instructions from Mapnes repo https://github.com/ciciplusplus/mapnes

* Windows: Use https://github.com/ciciplusplus/mapnes/tree/without-labels#windows
* Ubuntu: Use https://github.com/ciciplusplus/mapnes#ubuntu

Check that http://localhost:5000 shows map correctly in your PC browser

### 3. Prepare sdcard (on your PC)

Download an image from [here](https://drive.google.com/file/d/10T1K3DngfLaccrpSNzEJAVOtoMWZDbA9/view?usp=sharing) and write it to your sdcard using Raspberry Pi Imager or Etcher

### 4. Connect to WiFI (on your Raspberry Pi)

Boot Raspberry Pi normally, with monitor and keyboard

![](https://github.com/ciciplusplus/PiPU/blob/dynamic-palette/wiki/initial_boot.png)

Connect to your local WiFi, network should be one shared with your PC where Mapnes server is running

![](https://github.com/ciciplusplus/PiPU/blob/dynamic-palette/wiki/choose_wifi.png)

### 5. Configure IP of server (on your Raspberry Pi)

Open terminal and type `sudo geany /etc/rc.local`

![](https://github.com/ciciplusplus/PiPU/blob/dynamic-palette/wiki/edit_rclocal.png)

Uncomment 3 lines near the end (remove leading '#'' on each line)

Replace IP address on middle end of those lines with IP address of your PC (one from step 1)

```
sudo ssh -i /home/pi/.ssh/id_rsa -f -N -L 127.0.0.1:5000:192.168.1.19:5000 pi@raspberrypi
                                                         ^  replace ^
```

![](https://github.com/ciciplusplus/PiPU/blob/dynamic-palette/wiki/save_rclocal.png)

Save the file

### 6. Choose console mode on boot (on your Raspberry Pi)

In terminal, run `sudo raspi-config`

![](https://github.com/ciciplusplus/PiPU/blob/dynamic-palette/wiki/raspi_config_init.png)

Select System options -> Boot / Auto Login -> Console autologin

![](https://github.com/ciciplusplus/PiPU/blob/dynamic-palette/wiki/raspi_config_console.png)

Quit and power off your Raspberry Pi

### 7. Boot up (with your "NES DOOM" setup)

Plug in your Raspberry Pi to cartridge and insert it to NES

Power it up and in ~30 seconds you should see logo, then 8-bit map :)