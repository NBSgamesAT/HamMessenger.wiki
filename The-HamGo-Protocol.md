The HamMessenger is powered by a protocol called HamGo. That protocol than talks unencrypted over the HAMNET to deliver messages.

The protocol has 3 important bytes
* 0xAA: The start byte. Every message starts with that byte.
* 0xAB: The end byte. Every message stops with that byte.
* 0xEB: This byte should be seen as an escape byte. The start and start byte as well as the escape byte should be escaped with that symbol

## The Content of the message
Now, if you read through the code of HamMessenger/TCP Handling/TCPStuff.swift you can already make out how the protocol works.
BTW: I'm not a good wiki writer.

Here is a quick list of all the values in the protocols message
* HamGo Version: 2 bytes
* Sequence Counter: 8 bytes
* TTL: 1 byte
* Flags: 1 byte
* Source Length: 2 bytes
* Source: The CallSign of the sending station encoded in UTF-8.
* Contact Type: 1 byte
* Contact Length: 2 bytes
* Contact: The Contact is a small string specifying the destiny of the message.
* Payload Type: 1 byte
* Payload Length: **4** byte
* Payload: The entire payload



### HamGo Version
The HamGo Version is a 2 byte long (16bit) number giving away the version of the protocol. This value should be 1 or 2. **Highest Byte Last**

### Sequence Counter
The Sequence Counter is a 8 byte long number, randomly generated for each message. This should make it possible to tell if a message is being received twice.**Highest Byte last**

### TTL
Time to live. Just set it too 0xfe and everything should be fine

### Flags
Just set it to 0x00 and everything should be fine.

### Source Length
2 Bytes Long specifies how long the source is going to be.
**Highest Byte First**

### Source
The call of the sender in utf8 encoding. The the size of the byte array for the source length. **Don't reverse the array**

### Contact Type
The contact type is a number that can stop your message to appear valid. Sorry but you have to set it to 0x01 in order for the protocol to work right now

### Contact Length
The Contact Length in two bytes **Highest Byte First**

### Contact
The Contact/Destination of the message in a UTF8 encoded way. **Don't reverse any off the strings**

### Path Length
2 bytes with the **Highest Byte Last**, this is also one of those values that play no real role right now, as such, just put it to 0

### Path
Length set in **Path Length**. Currently set to [0x00] but is never sent because of the path length being 0.

### Payload Type
One byte that describes what the heck the message is supposed to be

The Payload type and their meaning is listed right here:
* 0x00 (CQ): CQ Calls (Both for CQ calls and the "I AM ONLINE/OFFLINE Call"). Put ALL into Contact
* 0x01 (DEBUG): DEBUG, Not really used but given the name, I think I know what it's good for.
* 0x02 (PC): Private Call, put the receivers call into contact
* 0x03 (ACK): Acknoledgement, don't ask me what that is
* 0x04 (GC): Group Chat, slightly out of order, because of the missing feature of fetching groups to talk too
* 0x05 (FIL): FILE Transfer. if you use this, make sure to open set the payload to **[0x00, 0x04, 0x00, 0x00, 0x00, 0x00, 0x00]** and the Payload Length to **7**
* 0x06 (BC): Broadcast message. That message is being sent to everyone
* 0x07 (EM): Emergency calls, feel free to display them as red.

### Payload Length
As opposed to all the other length messurements in this protocol, this one is 4 bytes long. **Highest byte comes last**

### Payload
The actual payload of the message, as always don't reverse the bytes in anyway. 

## The UTF8 standard.
An other things that need to come to attention is the fact that utf8 sometimes takes more than one byte for a character. Effected effected characters are all characters, that aren't in ASCII. Namely characters from other languages such as the sharp s (ß) from german.