# Configure

Byte 0 : 1-8 : Value between 1 and 8 for which pin you are configuring

Byte 1 : 0-255 : How Many LEDs does this device have?

Byte 2 : enum : Which device class:
* 0 - RGB Fan
* 1 - Led Strip
* 2 - something else

Byte 3 -> 19 : Name in ascii (can terminate with 13 or 0 pad)

Byte 20 -> 63: reserved for future expansion

# Write

LEDs are laid out in one continuous 3 byte stream. IE if you have a device with 2 LEDS on Pin 1, nothing on pin 2, 8 leds on pin 3 and 4 leds on pin 4 then you will have a total of 14 leds

Byte 0 : 9-240 : page - 9 for first page, 10 for second if needed etc

Byte 1 : RED of first LED

Byte 2 : GREEN of first LED

Byte 3 : BLUE of first LED

Byte 4 : RED of 2nd LED

Byte 5 : GREEN of 2nd LED

Byte 6 : BLUE of 2nd LED

...

Byte 61 : RED of 21st LED

Byte 62 : GREEN of 21st LED

Byte 63 : BLUE of 21st LED

if you have sent all the LEDS, 0 pad the remaining. if you need more leds send, send 2nd/3rd page

# Read Details

This will return the details set by configure as exactly as they were written

Byte 0 : 241-248 : Pin to query (plus 240)

if pin hasn't been configured, all 0's will be returned.








