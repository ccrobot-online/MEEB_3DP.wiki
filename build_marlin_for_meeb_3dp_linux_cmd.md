# A simple instructions
Use ubutnut 16.04 system as a example
## Setup python

    sudo apt install python
    sudo apt install python-pip
    
## Install the depend

    sudo apt install lib32z1
    
## Clone the Marlin

    git clone --recursive https://github.com/MarlinFirmware/Marlin.git -b bugfix-2.0.x My_marlin
    git pull origin pull/18138/head:meeb_3dp_board_pin_define
    
## Install the Platformio

    pip install --upgrade pip
    pip install -U https://github.com/platformio/platformio-core/archive/master.zip
    platformio update
    
## Setup the udev

    copy the ./My_marlin/buildroot/etc/udev/rules.d/99-platformio-udev.rules to /etc/udev/rules.d/
    
    and reset the system.

## Copy the config template files for your meeb_3dp board

All template files are in the Marlin_v2 folder of this repository, use ender3 printer as a example, copy 4 files:
- Marlin_v2\\_Statusscreen.h to My_marlin\Marlin
- Marlin_v2\\_Bootscreen.h to My_marlin\Marlin
- Marlin_v2\ender3\Configuration.h to My_marlin\Marlin
- Marlin_v2\ender3\Configuration_adv.h to My_marlin\Marlin

## Do your change
Configuration.h and Configuration_adv.h can be modified.

## Compile and upload
Connect your meeb_3dp board with USB cable. Use lsusb to make sure the USB is worked. 
    
    pio run -e STM32F103RC_cc_meeb_3dp -t upload
