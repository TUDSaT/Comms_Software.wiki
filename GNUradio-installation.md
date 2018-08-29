# GNU Radio installation guide
  
If you want to avoid the awkward installation process, give the [Docker container by Artur Scholz](https://gitlab.com/artur-scholz/docker-gnuradio) a try!  
> Hardware mapping is not complete yet!
  

------------------------------------------------------------
## Installation procedure
> This will only work for Ubuntu 16.04!
Execute the following commands on a freshly installed system:
```
sudo apt update && sudo apt upgrade -y
sudo apt install git cmake swig gnuradio -y
```

Now the GNU Radio Companion can be executed from the terminal with:
```
gnuradio-companion
```

------------------------------------------------------------
To be able to use the RTL-SDR, hackRF-one and LimeSDR you have to install the osmosdr package:
```
sudo apt install libusb-1.0-0-dev
git clone https://github.com/steve-m/librtlsdr
cd librtlsdr
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig
cd ..
cd ..
sudo apt install rtl-sdr 
sudo apt install libhackrf-dev
sudo add-apt-repository -y ppa:myriadrf/drivers
sudo apt-get update
sudo apt-get install limesuite liblimesuite-dev limesuite-udev limesuite-images
sudo apt-get install soapysdr soapysdr-module-lms7
sudo ldconfig
sudo apt-get install libsoapysdr-dev
sudo ldconfig
git clone https://git.osmocom.org/gr-osmosdr
cd gr-osmosdr
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig
sudo apt-get install libboost-all-dev swig
git clone https://github.com/myriadrf/gr-limesdr
cd gr-limesdr
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig
```
To use the gr-limesdr blocks you need the serialnumber of your LimeSDR which you can find out with the following command
```
LimeUtil --find
```

------------------------------------------------------------
Firmware Update on LimeSDR, Version 4 is needed to work with GNUradio:
- Open the Lime Suite GUI
- Options-->ConnectionSetting choose board and connect
- Modules-->Programming leave everything on automatic and klick Program

------------------------------------------------------------
## How to install custom hierarchical blocks in GNUradio

- Download custom .grc file
- Open it with GNUradio
- Generate .py file with F5
- Click "Reload Blocks" button
- Close GNUradio
- Reopen GNUradio and search in library under "Custom" or any other specified category
