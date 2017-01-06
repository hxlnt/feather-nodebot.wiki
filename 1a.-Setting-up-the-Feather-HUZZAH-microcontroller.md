Adafruit's Feather HUZZAH board comes with a Lua interpreter. That's cool, but what if you want to use it and your write code in Javascript? 

One option is to reflash the board with [Firmata](https://github.com/firmata/arduino) and then use a Javascript framework like [Johnny-Five](http://johnny-five.io/). Another option is [Flasher.js](https://github.com/thingsSDK/flasher.js/releases), which reflashes the board with [Espruino](http://www.espruino.com/) to run Javascript natively. Both options allow for control of the board over WiFi.

Flasher.js sounds really cool and looks like it might be simple to get up and running, but it was just released very recently, and I haven't had the chance to try it yet. So, step-by-step instructions for setting up the Feather HUZZAH using Firmata and Johnny-Five are below. If you're feeling adventurous, feel free to try Flasher.js! Incomplete instructions are at the end of this page.

# Setting up the Feather HUZZAH with Firmata and Johnny-Five on WiFi

## Software requirements
 - [Arduino IDE](https://www.arduino.cc/en/Main/Software), v. 1.6.4 or greater
 - [git](https://git-scm.com/)
 - [node](https://nodejs.org/en/) with npm v3 or greater
 - [USB driver installer](https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx)


 1. If you haven't already done so, [download](https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx) and install the USB driver for your OS. Mac users: See note below.
 2. Open the Arduino IDE and choose Preferences. Find the Additional Board Manager URLs field and enter the following URL: ``http://arduino.esp8266.com/stable/package_esp8266com_index.json``.
 3. In Tools > Board > Board Manager, search for ESP8266 and install the corresponding package.
 4. In Tools > Board, select Adafruit HUZZAH.
 5. Open terminal and run ``git clone https://github.com/firmata/arduino.git ~/Documents/Arduino/libraries/Firmata``. Once this is complete, restart the Arduino IDE.
 6. In File > Examples > Firmata, select StandardFirmataWifi. You'll need to make a few changes to this code.
   - Line 85 of StandardFirmataWifi.ino: uncomment define SERIAL_DEBUG.
   - Line 119 of wifiConfig.h: Set char ssid[] to the name of the WiFi (SSID) your laptop is connected to.
   - Line 151 of wifiConfig.h: Set wpa_passphrase to the password of the WiFi your laptop is connected to. Ensure that lines 148-151 are not commented out.
 7. Select File > Save As and save your firmware with a new name like StandardFirmataWifi-NodeBots. 
 8. Plug in the board and ensure that the correct COM port for your USB device is selected under Tools > Port.
 9. Click the verify button in the Arduino IDE (checkmark on the top left toolbar). Then, go to Tools > Serial Monitor to open the serial monitor. Once your code is verified, upload it by clicking the right arrow button. Once you see that the code has been uploaded 100%, you are good to go! In the serial monitor window, you should see a device IP address. Make note of this address, then close the serial monitor and Arduino IDE.
 9. You can now disconnect the Feather from computer and attach the USB power bank to the micro USB port on the Feather. This will power the Feather (but not the motors).
 10. Now that the device is set up, let's get some code! Clone this repo to your local machine (``git clone https://github.com/hxlnt/feather-nodebot.git`` at command line).
 11. Then, ``cd feather-nodebot`` and hit Enter. Then, ``npm install`` and hit Enter. This will install the Johnny-Five library as well some basic code to control your robot over WiFi.
 12. Open index.js and replace "192.168.XX.XX" with the IP address from step 9. You'll customize the other two lines when you register your bot.
 13. To drive your bot, type ``node index.js`` at the command line. You should see an output similar to this one upon a successful connection:
``
1481283325844 Device(s) Firmata
1481283345878 Connected Firmata
1481283369317 Repl Initialized
>> 
``
Inside the Node.js command prompt, use the keyboard keys up, right, and left to drive the car. Press the space bar to stop the car. Press q to quit.


# Setting up the Feather HUZZAH with Flasher.js

# Software requirements
 - [node](https://nodejs.org/en/)
 - [flasher.js](https://github.com/thingsSDK/flasher.js/releases)
 - [USB driver installer](https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx)


 1. If you haven't already done so, [download](https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx) and install the USB driver for your OS. Mac users: See note below.
 2. If you haven't already done so, [download](https://github.com/thingsSDK/flasher.js/releases) and install flasher.js for your OS.
 3. Visit the [Flasher.js development guide](https://guides.thingssdk.com/thingssdk_cli/getting_started.html) and the [Espruino projects page](http://www.espruino.com/Tutorials) to get a sense for how to use the platform.
 4. ???
 5. NodeBot!


## Note for Mac OS X users installing USB drivers
The USB driver installation process was a little tricky for me--I ended up running the installer, then navigating to the folders created by it, finding the OS X folders, and running another installer inside there. The Arduino IDE didn't recognize the COM port at first. I tried a combination of restarting the machine with the device plugged in, changing ports, and changing cables 'til it just worked, but it wasn't clear what exactly was the magic combination that got it up and running. You can see some debugging information [here](http://community.silabs.com/t5/Interface-Knowledge-Base/Troubleshooting-the-CP210x-USB-to-UART-Bridge-VCP-Drivers-on-a/ta-p/159012). If you are unable to get this working on a Mac, see if you can borrow a PC for a bit--you only need to flash the device once.
