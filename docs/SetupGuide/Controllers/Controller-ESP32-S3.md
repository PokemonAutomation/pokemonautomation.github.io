# Espressif ESP32-S3

**Video tutorial:** Pokemon Automation Wired setup with ESP32-S3: [https://youtu.be/ezBuwk48z8w](https://youtu.be/ezBuwk48z8w)

<hr>

The ESP32-S3 is by far the easiest wired controller setup for the simple reason that it has 2 USB ports. Since wired controllers are the most reliable setups, the ESP32-S3 has become the go-to controller for automation.

If you are setting up a wired controller setup for the first time, we recommend this option.

<img src="../Images/ESP32-S3/ControllerSetup-ESP32-S3.jpg" width="45%"> <img src="../Images/ESP32-S3/ControllerSetup-ESP32-S3-Setup.jpg" width="45%">


Note that ESP32 and ESP32-S3 are different controllers made by the same company (Espressif).

 - ESP32 (aka ESP32-WROOM) is used for the wireless controller setup.
 - ESP32-S3 is used for this wired setup.

While the ESP32-S3 supports Bluetooth, it only supports Bluetooth LE. The Nintendo Switch's wireless controllers use Bluetooth Classic. Therefore, the ESP32-S3 cannot be used for a wireless setup the same way the ESP32 can. However, the ESP32-S3 has 2 USB ports. Thus it can connect to both the computer and the Switch for very easy wired controller setup that eliminates the headache of the external UART from the old Arduino/Teensy setups.

## Hardware Setup:

**Required Hardware (Full List):**

1. A regular [Nintendo Switch](../index.md#the-nintendo-switch) and its accessories (dock, power cable, HDMI cable). (You cannot use a Switch Lite.)
2. A [computer](../index.md#the-computer-the-player) running x64 Windows. (or another OS if you are able to set it up.)
3. A [video capture card](../index.md#video-capture-card-the-computers-eyes).
4. An ESP32-S3 microcontroller.
5. Two USB-C cables. One connects the ESP32-S3 to the computer while the other connects it to the Switch.

\#1-3 are part of the initial setup so you should have all of these already.

**Estimated Total Cost (USD):** (not including computer and Nintendo Switch)

- **Single Setup:** $25 - $35
    - Capture Card: $10 - $20
    - ESP32-S3: $10
    - 2 x USB Cables: $5
- **Bulk Purchase:** ~$18 per setup
    - Capture Card: $10
    - ESP32-S3: $6
    - 2 x USB Cables: < $2

<img src="../Images/ESP32-S3/ControllerSetup-ESP32-S3-Setup-Annotated.jpg" width="800">

**Important:** There are many variants of the ESP32 microcontroller. Only the ESP32-S3 will work. So you must get that specific model. (e.g. Don't get the ESP32-WROOM, or ESP32-S2-WROOM, or ESP32-C2, etc.)


### Recommended Purchase Links:

**Capture Card:** [See previous section.](../index.md#video-capture-card-the-computers-eyes)

**ESP32-S3 Microcontroller:**

| **Quantity** | **Price / Unit** | **Shopping Link** |
| --- | --- | --- |
| 1 (no pins) | $10 / unit | [https://www.amazon.com/gp/product/B0BVVGNBB3/](https://www.amazon.com/gp/product/B0BVVGNBB3/) |
| 3 (no pins) | $6 / unit | [https://www.amazon.com/gp/product/B0C9H7Y66W/](https://www.amazon.com/gp/product/B0C9H7Y66W/) |

Even though these are all made in China, AliExpress isn't much cheaper. (~$6/unit in bulk)

**Important:**

The ESP32-S3 exists in two variants: 1 USB or 2 USBs. You must get a model that has 2 USB ports on it. 

We recommend getting ones without pins since you don't need them. Having the pins is a liability for accidentally shorting out and damaging the board.

<img src="../Images/ESP32-S3/ControllerSetup-ESP32-S3-Board.jpg" width="66%">

**USB Cables:**

- USB-C -> USB-A: [https://www.amazon.com/Charging-Durable-Station-Compatible-Samsung/dp/B08LL1SVZD](https://www.amazon.com/Charging-Durable-Station-Compatible-Samsung/dp/B08LL1SVZD)
- USB-C -> USB-C: [https://www.amazon.com/3-Pack-Charging-Braided-iPhone-Samsung/dp/B0D222QDF1](https://www.amazon.com/3-Pack-Charging-Braided-iPhone-Samsung/dp/B0D222QDF1)

Pick the ones that are appropriate for your computer and Switch dock.

### Hardware Assembly:

Unlike the ESP32 wireless setup, there are two USB ports. They are not interchangable so you must connect the right ones to the right places.

1. Turn your ESP32-S3 over to the back side. Next to each of the two USB ports, you will see the labels "USB" and "COM" (or "UART" and "OTG"). These identify which port is which.
2. Connect the "USB"/"OTG" side to your Nintendo Switch.
3. Connect the "COM"/"UART" side to your computer.

<img src="../Images/ESP32-S3/ControllerSetup-ESP32-S3-Backside.jpg" width="45%"><img src="../Images/ESP32-S3/ControllerSetup-ESP32-S3-Backside-2.jpg" width="45%">

And that's it! One extra cable compared to the ESP32 wireless setup, but still much simpler than the Arduino/Teensy setups. The "COM" port is the built-in UART that eliminates the need to manually wire up an external UART.


## Software Setup

### Step 0: Getting Ready

Make sure you have everything else setup so that it looks like this:

<img src="../Images/GeneralSetup-CC.jpg">

If not, you should go back to the [general setup guide](../index.md) and start over.


### Step 1: Enable "Pro Controller Wired Communication".

Go into your Switch settings and enable the following option. This step is required for wired Pro Controllers and Joycons.

<img src="../../Images/Controllers/NS-ProControllerEnable.jpg">

For those of you revisiting this page, you will notice that this step is new. This is because we have begun pushing everyone to use the Pro Controller since it has more features.


### Step 2: Install UART drivers (potentially)

Depending on exactly which ESP32-S3 model you bought, you may need to install UART drivers.

Open up Device Manager and look for ESP32-S3 under "Ports". If you don't see it, then you might not the correct driver installed. Or try a different USB port.

If you need drivers, it will either be CH340 or CP210x, depending on what ESP32-S3 model you have. If you don't know which one you have, install both.

Install the appropriate driver for it:

- CP210x: [https://www.silabs.com/documents/public/software/CP210x_Windows_Drivers.zip](https://www.silabs.com/documents/public/software/CP210x_Windows_Drivers.zip)
- CH340: [https://www.arduined.eu/ch340-windows-10-driver-download/](https://www.arduined.eu/ch340-windows-10-driver-download/)

Only do this step if you do not see ESP32-S3 show up in device manager as a serial (COM) device.


### Step 3: Flash the firmware to the ESP32.

**Flash the ESP32:**

1. Download the Espressif flash utility: [https://dl.espressif.com/public/flash_download_tool.zip](https://dl.espressif.com/public/flash_download_tool.zip)
2. Unzip, then run `flash_download_tool_3.9.7.exe` (version number may vary)
3. When you see the following menu, select "ESP32-S3", "Develop", and "UART". Then hit OK.

    <img src="../Images/ESP32-S3/ControllerSetup-ESP32-S3-Flash-0.jpg">

4. You will then be prompted with this complicated window. Fill everything as follows:

    - Check the box for the first entry, at the top left.
    - For the first entry, click on the `...` and browse for `Firmware/PABotBase2-ESP32-S3-<version>.bin` in the serial programs download folder.
    - The right-most box should be a zero.
    - **The top row should now be green** (see image below). If not, ensure that the top left checkbox is checked.
    - At the bottom right corner, select the COM port of your ESP32-S3.
    - Change "BAUD" to 460800.

    <img src="../Images/ESP32-S3/ControllerSetup-ESP32-S3-Flash-1.png">

5. Click Start and it should flash the PABotBase firmware to your ESP32-S3.

    If everything worked correctly, you should see a green progress bar like this. If you see that it gets stuck printing out `...` and never makes progress, see [troubleshooting](#unable-to-flash-the-esp32-s3-stuck-on).

    <img src="../Images/ESP32-S3/ControllerSetup-ESP32-S3-Flash-2.jpg">

6. Reboot your ESP32-S3. You can do this either by:

    - Pressing either the `EN` or `RESET` button on the ESP32-S3.
    - Unplugging both USB cables and plugging them back in.


### Step 4: Navigate to the Grip Menu

This step isn't strictly needed for wired controllers since they can connect from almost anywhere. But this tutorial will use the grip menu anyway since it's easiest to see the controllers on the Switch.

To get there from the Switch Home screen: `Controllers` (button next to the Settings gear) -> `Change Grip/Order`

<img src="../Images/GripMenu3.png">


### Step 5: Connect the ESP32-S3 to the Computer Control program

1. At the top for the "Controller" option, click the dropdown and select `Serial: PABotBase2` (Make sure you choose `Serial: PABotBase2` and not `Serial: PABotBase`!)
2. In the next dropdown, select your serial device. On Windows it will be something like `COM3`.

If you don't see the device in the dropdown, you probably need to refresh it (especially if you kept the program open since Step 0). You can refresh the list by clicking "Reset Ctrl".

If everything worked correctly, it will look like this:

<img src="../Images/ESP32-S3/ControllerSetup-ESP32-S3-Connected-Cropped.png">


### Step 6: Connect the ESP32-S3 to the Switch.

1. In the 3rd dropdown, choose "NS1: Wired Pro Controller".
2. Click the video feed to activate the keyboard controls.
3. Press ENTER on your keyboard.

You should now see a controller show up on the Switch.

<img src="../Images/ESP32-S3/ControllerSetup-ESP32-S3-Connected.jpg">

**Status Indicator:**

- The 3 colored dots should match the colors of the controller as shown in the Switch. This helps to distinguish controllers if you have multiple of them. You can change the colors in the `Nintendo Switch -> Framework Settings` menu.
- The four alpha-numeric characters after `Paired:` are the last 2 bytes of the MAC address of the Switch that the controller is paired with.
- The 4 vertical lines after `Connected:` are the player lights that are normally found on a real controller.


### Step 7: Test the connection

You can control your Switch from the keyboard. Click on the video display to activate the keyboard controls. Then try pressing some buttons. You can view the keyboard -> controller mapping by clicking on the "keyboard layout" at the bottom left corner of the program.

The default keyboard layout is the English QWERTY layout. If you have a different layout, you can change the mappings in `Nintendo Switch -> Framework Settings` and scroll down to the controller mapping tables.

We recommend familiarizing yourself with the keyboard controls as this is the preferred way to control your Switch while setting up to run a program. In effect you can play your Switch from your computer. While it's not as nice as using a native controller, it is good enough to easily setup programs - especially if you're doing this remotely where you do not have physical access to the Switch.

<img src="../Images/ESP32-S3/ControllerSetup-ESP32-S3-Controls.jpg">

**Controller Types:**

You will notice that there are 7 controller options:

- None
- [HID: Keyboard](../ControllerGuide.md#hid-keyboard)
- [NS1: Wired Controller](../ControllerGuide.md#ns1-wired-controller)
- [NS2: Wired Controller](../ControllerGuide.md#ns2-wired-controller)
- [NS1: Wired Pro Controller](../ControllerGuide.md#ns1-wired-pro-controller)
- [NS1: Wired Left Joycon](../ControllerGuide.md#ns1-wired-leftright-joycon)
- [NS1: Wired Right Joycon](../ControllerGuide.md#ns1-wired-leftright-joycon)

Click on the link for detailed documentation for the controller type. "None" simply idles the ESP32-S3 so it isn't trying to connect to a Switch. The others tell the ESP32-S3 to act as that controller respectively. Setting to "None" is a convenient way to disconnect the ESP32-S3 so you can connect your physical controller.


### Step 8: You are done!

If keyboard commands are working (along with video and audio), you are done!

Try clicking on other programs on the sidebar. You will find that all of them are "virtual consoles" that will accept keyboard commands. At the top of every program is a link to the wiki that explains how to set up and use that program.

Continue on to [Finishing Up](../index.md#step-4-finishing-up)!





## Troubleshooting:

### Unable to flash the ESP32-S3. (stuck on `...`)

If you see that it gets stuck printing out `...` and never makes progress, try one of these:

**Solution 1:**

  1. Start the flash such that it is printing out `...`
  2. Press and hold the `BOOT` button on the ESP32-S3.
  3. Release the `BOOT` button when you see the green bar make progress.
     
**Solution 2:**

  1. Start the flash such that it is printing out `...`
  2. Press and hold the `RESET` (EN) button.
  3. Press and hold the `BOOT` button.
  4. Release the `RESET` (EN) button.
  5. Release the `BOOT` button.

If neither solution works:

 - Try a different USB port on your computer.
 - Try putting a USB2 hub between the computer and the ESP32-S3.
 - Make sure the correct USB port on the ESP32-S3 is connected to the computer. Connect the "COM"/"UART" side to your computer. The ports may be labeled on the board's underside. The port labeled as "OTG" should not be connected to your computer.

If nothing works, you are not alone! This is a common problem with ESP32 boards.

 - Further reading: [https://www.reddit.com/r/esp32/comments/11awl5h/a_fatal_error_occurred_failed_to_connect_to_esp32/](https://www.reddit.com/r/esp32/comments/11awl5h/a_fatal_error_occurred_failed_to_connect_to_esp32/)
 - Come to [our Discord](https://discord.gg/cQ4gWxN) for help.

### Unable to flash the ESP32-S3: `no log file output`

- Try switching the USB cable. Make sure it supports data transfer, not just power delivery.
- If you're using a USB hub, try plugging the USB cable directly into your computer.
- Ensure the USB cable is connected to the correct port on the ESP32-S3. The two ports are NOT interchangeable. See [Hardware Assembly](#hardware-assembly) above.
- When plugging in the ESP32, the device should show up in `Device Manager`, under Ports.

### Problem with flashing ESP32-S3: Download tool shows `FINISH`, but no green progress bar appeared.`
Ensure the top left checkbox is checked. The top row should be green. Ensure the correct COM is selected, and BAUD is set to 460800. Then try flashing again.

### Unable to connect to the ESP32-S3. e.g. stuck on `Connecting...`

If you are unable to connect to the ESP32 in step 2 it means the ESP32-S3 either isn't booting up properly, or it isn't properly flashed. 

Try the following:

 - Ensure you have reset the device. Try disconnecting all cables to the ESP32-S3 device, then reconnect them.
 - Ensure the USB cables are connected to the correct ports on the ESP32-S3. The two ports are NOT interchangeable. See [Hardware Assembly](#hardware-assembly) above.
 - Try different USB cables and different USB ports. Sometimes it will not flash properly over certain USB ports. Ensure the USB cable supports data transfer.
 - Ensure that the flash tool is in the correct mode (for ESP32-S3). Ensure you selected the correct .bin (for ESP32-S3).
 - If this still fails, review [step 3](#step-3-flash-the-firmware-to-the-esp32) above (Flash the firmware to the ESP32) and ensure that you flashed the firmware properly onto the device.
    - When flashing, ensure that the top left checkbox is checked. The top row should be green.
    - Make sure the correct USB port on the ESP32-S3 is connected to the computer. Connect the "COM"/"UART" side to your computer. The ports may be labeled on the board's underside. The port labeled as "OTG" should not be connected to your computer.
  
### Unable to connect to the Switch. e.g. "Connected: No - Ready: No"
Likely an issue with the connection from the ESP32-S3 to the Switch. 

- Try a different USB cable that connects the ESP32-S3 to the Switch; make sure it supports data transfer.
- Try a different USB port on the Switch dock.

### Keyboard controls don't work.

If you find that you're unable to get any button presses to show up on the Switch (keyboard controls don't work and programs aren't doing anything), it's likely that the ESP32-S3 is not connected to the Switch.

There can be many causes of this:

1. You're inside a game that only allows one controller and the ESP32-S3 is not the primary controller because there's another controller connected to it. In this case, disconnect that other controller.
2. The Switch is bugged out and won't accept any wired controller. Try redocking your Switch, entering/exiting sleep mode, or rebooting it completely.

<hr>

**Credits:**

- Kuroneko/Mysticial
- jw
- kichithewolf

**Discord Server:** 

[<img src="https://canary.discordapp.com/api/guilds/695809740428673034/widget.png?style=banner2">](https://discord.gg/cQ4gWxN)

















