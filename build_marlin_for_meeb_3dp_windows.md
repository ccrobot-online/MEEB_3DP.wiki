# A simple instructions

## Setup VSCode
Open the official Microsoft's Visual Studio Code download page here:
https://code.visualstudio.com/download

Select the Windows version, download and install it.

## Setup PlatformIO IDE for VSCode
PlatformIO IDE is a plugin for VSCode:

![platformio-ide-vscode-pkg-installer](https://user-images.githubusercontent.com/4132539/83121077-70a4a180-a104-11ea-9180-2873bf342c37.png)
- Open VSCode Extension Manager
- Search for official PlatformIO IDE extension
- Install PlatformIO IDE.

## Download the newest marlin code
Download the official Marlin firmware from directly here:
https://github.com/MarlinFirmware/Marlin/archive/bugfix-2.0.x.zip

Than make a new folder called my_marlin, and unzip the zip file to **my_marlin** folder.

## Copy the config template files for your meeb_3dp board

All template files are in the Marlin_v2 folder of this repository, use ender3 printer as a example, copy 4 files:
- Marlin_v2\\_Statusscreen.h to my_marlin\Marlin
- Marlin_v2\\_Bootscreen.h to my_marlin\Marlin
- Marlin_v2\ender3\Configuration.h to my_marlin\Marlin
- Marlin_v2\ender3\Configuration_adv.h to my_marlin\Marlin

## Do your change
Configuration.h and Configuration_adv.h can be modified.

## Compile and upload
Connect your meeb_3dp board with USB cable. Make sure the maple driver is setuped and worked too. 

Open vscode ide, than open the my_marlin folder from the ide by click [open folder] button, click the platformio icon from the left, select the **env:STM32F103RC_cc_meeb_3dp** from the list, and click the Build icon. Wait for the build process to complete, and than click the upload icon to download the new generated bin file to the board. Also, You can find the firmware file in .pio/build/STM32F103RC_cc_meeb_3dp/firmware.bin

## More read

https://marlinfw.org/docs/basics/install_platformio_vscode.html


