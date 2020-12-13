# Configure

Byte 0 : 0 : Command Identifier (0 = configure)

Byte 1 : 1-8 : Value between 1 and 8 for which pin you are configuring

Byte 2 : 0-255 : How Many LEDs does this device have?

Byte 3 : enum : Which device class:
* 0  -      Fan
* 1  -      LedStrip
* 2  -      GPU
* 3  -      MotherBoard
* 4  -      Keyboard
* 5  -      Keypad
* 6  -      Mouse
* 7  -      MousePad
* 8  -      Headset
* 9  -      HeadsetStand
* 10 -      PSU
* 11 -      Cooler
* 12 -      Memory
* 13 -      Speaker
* 14 -      Bulb
* 15 -      Other
* 16 -      AIO
* 17 -      WaterBlock

Byte 4 -> 20 : Name in ascii (can terminate with 13 or 0 pad)

Byte 21 -> 63: reserved for future expansion

## Response

will return 64 report replicating what was sent with first byte replaced with 128

# Write

Byte 0 : 1 : Command Identifier (1 = write)

Byte 1 : 1-8 : Pin

Byte 2 : 0-255 : Page

Byte 3 : RED of first LED

Byte 4 : GREEN of first LED

Byte 5 : BLUE of first LED

Byte 6 : RED of 2nd LED

Byte 7 : GREEN of 2nd LED

Byte 8 : BLUE of 2nd LED

...

Byte 60 : RED of 20th LED

Byte 61 : GREEN of 20th LED

Byte 62 : BLUE of 20th LED

if you have sent all the LEDS, 0 pad the remaining. if you need more leds send, send 2nd/3rd page

## Response

will not return a response

# Read Details

This will return the details set by configure as exactly as they were written

Byte 0 : 2 : Command Identifier (2 = read)
Byte 1 : 1-8 : Pin to query 

if pin hasn't been configured, all 0's will be returned.

## Response

will return 64 report in the same format as the config packet with first byte replaced with 128

# Present

This will tell the device to present its LEDs

Byte 0 : 3 : Command Identifier (3 = present)







