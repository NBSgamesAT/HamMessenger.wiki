The HamMessenger is powered by a protocol called HamGo. That protocol than talks unencrypted over the HAMNET to deliver messages.

The protocol has 3 important bytes
* 0xAA: The start byte. Every message starts with that byte.
* 0xAB: The end byte. Every message stops with that byte.
* 0xEB: This byte should be seen as an escape byte. The start and start byte as well as the escape byte should be escaped with that symbol

## The Content of the message
Now, if you read through the code of HamMessenger/TCP Handling/TCPStuff.swift you can already make out how the protocol works.
