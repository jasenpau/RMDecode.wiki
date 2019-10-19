# Protocol
Data is sent using NEC protocol (almost). You can read how the protocol itself works [here](https://www.sbprojects.net/knowledge/ir/nec.php).  
In a nutshell, it allows you to send 32 bits of data. That's 4 bytes, exactly the length of `long` or `float`.  
It has 3 fields:
1. 16 bits for device address.
2. 8 bits for command.
3. 8 bits for inverted command.

# Data messages
RoboMote sends 5 types of messages in order:
* Transmission start
* Strategy
* Variable header
* Variable data
* Transmission end

Messages themselves are encoded using NEC protocol, but don't exactly follow its data fields.

Each message is composed like this (except Variable data):
1. 12 bit address field
2. 4 bit command type field
3. 8 bit data field
4. 8 bit inverted data field.

## Transmission start
Signals the start of transmission and contains the number of total messages to be sent.
```c
Command type value: 0x1
Data field: uint8_t
```

## Strategy
Sends selected strategy as a number.
```c
Command type value: 0x2
Data field: uint8_t
```

## Variable header
Signals the start of a variable, sends index of the variable in original order. *Order data is received, but ignored*
```c
Command type value: 0x3
Data field: uint8_t
```

## Variable data
Sends the whole variable in raw bits. NOTE: since variable data takes up the whole message, no address, command and inverse data is sent/received.  
These messages MUST follow after variable header messages.
```c
Whole message: uint32_t
```

## Transmission End
Signals the end of a variable and contains the number of total messages sent.
```c
Command type value: 0x6
Data field: uint8_t
```