**Starting from Raspbian Buster (2019-09-26-raspbian-buster)**

Download NodeJS from Source for Arm v7
Follow this tutorial with to add symlinks so node works with SUDO! (<--- 2hrs!) https://github.com/nodejs/help/wiki/Installation

#### Node.js Related
* Verify pigpio C Library is installed already
  * should be installed with Buster check it via "sudo pigpiod -v"
  * add pigpio node library via "npm install pigpio"
* Install onoff "npm install onoff"
* Install EasyTimer.js "npm install easytimer.js"
* sudo apt-get install mpg123

#### to have Electron app start at Boot

edit: sudo nano /etc/xdg/lxsession/LXDE-pi/autostart

append: @npm start --prefix ~/arena-controller/code/main
### for Audio out of Aux Jack
amixer cset numid=3 1

### for Audio out of HDMI
amixer cset numid=3 2

### app needed for audio
sudo apt-get install mpg123