Picoder is a low cost, low-overhead keyboard encoder software for the Raspberry Pi Pico RP2040 devices aimed primarily for emulators like MAME and indie arcade games. It is based on original code examples from Jeff Epler and the original Picoder code from Don Panetta at the Arcade-Museum message board. It has been updated by me to support the latest circuit python and hybrid boot+NKRO HID descriptor. It will allow you to have a fully featured encoder for your MAME arcade or indie game project without the high cost of a Ultimarc Ipac. The latest build also includes a shifted function to add additional keys for utility functions. The code is written in Python using the circuitpython bootloader and libraries.





## **Quick instructions:**

-Download the picoder UF2 firmware.

-Hold the BOOTSEL button down on your raspberry pi pico and then plug your Pico into your PC using a USB cable. Your Pico should appear as a usb mass storage device on your PC.

-Drag the picoder UF2 firmware into your Pico drive folder. Your Pico may restart once or twice and then reappear. Picoder is already configured using default MAME keys.

## **Manual Instructions:**

-Download the CircuitPython 10x UF2 bootloader from https://circuitpython.org/board/raspberry_pi_pico/

-Hold the BOOTSEL button down on your raspberry pi pico and then plug your Pico into your PC using a USB cable. Your Pico should appear as a usb mass storage device on your PC.

-Drag the CircuitPython UF2 firmware into your Pico drive folder. Your Pico may restart once or twice and then reappear as a mass storage device with different folders.

-Download Picoder, decompress and dump the contents of the folder into the root of your Pico drive. The Picoder zip file already contains the needed external circuitpython HID libraries. Your PC should ask if you would like to overwrite files. Click yes. Your Pico should reset. You can confirm that BOOT+NKRO descriptor is enabled by opening the boot\_out.txt. The string "enabled HID with hybrid NKRO keyboard" should appear.

See provided picoder_pinout.jpg for the standard corresponding pins. You can test your keys and Rollover code by using Microsoft's Keyboard Ghosting Demo
https://www.microsoft.com/applied-sciences/projects/anti-ghosting-demo

## **Editing keys:**
&#x20;   Open your pico's storage drive and open picoder-config.html using your favorite web browser. Chrome and Chromium derivative browsers will allow you to edit your entire circuitpython directory from within the browser. Simply click on the "Link to circuitpython" button at the top and Chrome based browsers ask you to give permissions to edit files locally. Press allow and your browser will automatically load active keymap that is currently on your pico. If you are using other browsers you will have to load your keymap by clicking on the "Load JSON" link and pointing your browser to the location of your JSON. By manually loading and saving your JSON keymap file you can also have multiple keymap configurations saved on your Pico's drive. You can select secondary keymaps stored and create new keymaps stored in your pico by using the dropdown menu.

Editing keys is a simple as clicking on the corresponding pin on the web image of the pico and changing the key in the dropdown menu. 

![](picoder_web_config.jpg)

## **Default Key Map:**
Picoder is configured out of the box to have the following key configuration mapped to MAME.
![](picoder_pinout.jpg)
