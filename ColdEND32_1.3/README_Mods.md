# ColdEND32

Firmware for ColdEND32 controller supporting various displays

Installation and configuration:

1. Download and import the following libraries depending on your display:

   **SSD1306 or SH1106 or SSD1309** 
https://github.com/olikraus/U8g2\_Arduino

   **HT16K33**
https://github.com/adafruit/Adafruit\_LED\_Backpack

   **LCD 16x2 or 16x4**
https://github.com/fdebrabander/Arduino-LiquidCrystal-I2C-library

2. Uncomment (define) the appropriate display in config.h. Note that only one type of
display at one time is allowed so don't forget to comment the other ones.
For 7 segment LED displays, don't forget to jumper different I2C addresses for both
displays and enter these values in config.h ("LED1\_ADD" and "LED2\_ADD").
3. Uncomment (define) MOMENTARY\_SWITCH if you want to use monentary switches.
Required library: https://github.com/thomasfredericks/Bounce2
For solid state switches leave MOMENTARY\_SWITCH commented.
4. Uncomment (define) DRAIN\_SYSTEM if you want to have the option to drain the coolant
pump and pipes anytime. To drain your system, turn the coolant pot all the way down
and push the fast mode switch.
5. Uncomment (define) REMOTE\_CTRL if you want to control your ColdEND32 system from the
CNC controller with a 24V solid signal (must be connected to input #4). Please note
that momentary switches are required!
6. Uncomment (define EXT\_LED for external LEDs indicating active mist, air or spit mode.
LEDs will be connected to first 3 pin pairs of JP5 (inner pin: +5V, outer Pin: GND).
Please use appropriate resistors!
7. Flash your ColdEND controller and do a first check:

|Problem|Solution|
|-|-|
|Pump speed range does not match requirements|Edit MIN\_RPM and/or MAX\_RPM|
|Flow direction of pump is wrong|Change FLOW\_DIR|
|Fast mode speed is too slow/fast|Edit FAST\_RPM|
|Spit mode speed is too slow/fast|Edit SPIT\_RPM|
|Spit time range dows not match requirements|Edit MIN\_SPIT\_TIME and/or MAX\_SPIT\_TIME|
|Spit mode does not start at times|Slightly increase SWITCH\_DEBOUNCE|
|Momentary switches do not work properly|Slightly increase SWITCH\_DEBOUNCE|
|16x4 LCD rows 3 and 4 starting at wrong position|Uncomment FIX16X4|
|Display seems to be too slow|Decrease REFRESH\_TIME|
|Mist or Spit pot values are jumping|Try lower POT\_FILTER values|
|Mist or Spit pot values are still jumping|Increase POT\_LOOP to 2 or 3|

8. If any of these values have been altered, you need to flash the controller once again.



**HISTORY:**

* v1.3: Fix issues on timer using ESP32 Arduino Core 3.x
* v1.2: Fix some 16x4 LCD row 3 and 4 starting at wrong positions
* v1.1: Added support for external LEDs indicating the active mode (mist, air or spit)
* v1.0: Initial firmware for ESP32 controlled pump board

