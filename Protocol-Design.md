# Configure

Byte 0 : 0 : Command Identifier (0 = configure)
Byte 1 : 1-8 : Value between 1 and 8 for which pin you are configuring

Byte 2 : 0-255 : How Many LEDs does this device have?

Byte 3 : enum : Which device class:
* 0 - RGB Fan
* 1 - Led Strip
* 2 - something else

Byte 4 -> 20 : Name in ascii (can terminate with 13 or 0 pad)

Byte 21 -> 63: reserved for future expansion

## Response

will return 64 report replicating what was sent with first byte replaced with 128

# Write

LEDs are laid out in one continuous 3 byte stream. IE if you have a device with 2 LEDS on Pin 1, nothing on pin 2, 8 leds on pin 3 and 4 leds on pin 4 then you will have a total of 14 leds

Byte 0 : 1 : Command Identifier (1 = write)
Byte 1 : 1-255 : page

Byte 2 : RED of first LED

Byte 3 : GREEN of first LED

Byte 4 : BLUE of first LED

Byte 5 : RED of 2nd LED

Byte 6 : GREEN of 2nd LED

Byte 7 : BLUE of 2nd LED

...

Byte 59 : RED of 20th LED

Byte 60 : GREEN of 20th LED

Byte 61 : BLUE of 20th LED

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








