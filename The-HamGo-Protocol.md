The HamMessenger is powered by a protocol called HamGo. That protocol than talks unencrypted over the HAMNET to deliver messages.

The protocol has 3 important bytes
* 0xAA: The start byte. Every message starts with that byte.
* 0xAB: The end byte. Every message stops with that byte.
* 0xEB: This byte should be seen as an escape byte. The start and start byte as well as the escape byte should be escaped with that symbol

## The Content of the message
Now, if you read through the code of HamMessenger/TCP Handling/TCPStuff.swift you can already make out how the protocol works.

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
The HamGo Version is a 2 byte long (16bit) number giving away the version of the protocol. This value should be 1 or 2.

### Sequence Counter
The Sequence Counter is a 8 byte long number, randomly generated for each message. This should make it possible to tell if a message is being received twice.