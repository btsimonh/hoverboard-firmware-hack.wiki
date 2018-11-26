Welcome to the hoverboard-firmware-hack wiki!


Protocol description and operation:

Proposed change to protocol:
from:

```
0x02
len 1-255
(cmd)
data
CS - (0 - (sum of all bytes from len onwards)
```

to:
'machine' Protocol consist of:
```
0x02 - StartOfMessage ('SOM')
len - byte length 2-255
CI - byte continuity counter 
(cmd)
data
CS - (0 - (sum of all bytes from len onwards/or CRC - the STM32 has a hw CRC module)
```

Note on continuity counter:

Terms:

Unsolicted/Originated - a message send NOT in response to another message


* Will increment for each message Originated by an end.
* Will equal the CI of a message being responded to.

e.g. 
* if controller sends a command which will just get ACK, the ACK will carry the CI of the message being ACKed.
* if controller sends a command which will solicit a response, the response will carry the CI of the message being responded to.
* if hoverboard sends an unsolicited message, then it will contain a CI one more than the last unsolicited message send.

* unsolicited messages will have base command 0-0x7f
* responses will have base command 0x80-0xff

All unsolicited messages must be responded to by either a response message or an ACK.
 
* If an end sends a message, it should not send another until a response or ACK has been received.
* If an end receives a NACK, it should resend the last message with the same CI, up to 2 retries.
* If an end does not receive a response within 500ms, it should resend the last message with the same CI, up to 2 retries.

sending messages and receiving messages are independent - e.g. if expecting an ACK, and a new message is received, the ACK should still be expected.


Q:

is this too complex?

* It requires storage of the last message sent, and state at each end.
* It requires timeout implementations at both ends
* The same code should work at both ends (ok, so I'll have to convert to JS).
* Will it put others off from using it?

Comments phail:
* Why different base commands if Message is unsolicited or a response? Or do you just want to use one bit of the base command to flag it as a response? If so, I think it would be good to carry also the base message CI to link both.
* But I'already get the feeling, that this is getting quite complex. Maybe just ACK every Message with the CI? And the response is sent as a separate message with a new CI.
* Added proposal for CRC instead of checksum