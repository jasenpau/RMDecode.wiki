# Protocol
Data is sent using NEC protocol (almost). You can read how the protocol itself works [here](https://www.sbprojects.net/knowledge/ir/nec.php).  
In a nutshell, it allows you to send 32 bits of data. That's 4 bytes, exactly the length of `long` or `float`.  
It has 3 fields:
1. 16 bits for device address.
2. 8 bits for command.
3. 8 bits for inverted command.

# Data messages
RoboMote sends 5 types of messages in order when sending strategy information:
* Transmission start
* Strategy
* Variable header
* Variable data
* Transmission end

Independent data messages:
* Event

Messages themselves are encoded using NEC protocol, but don't exactly follow its data fields.

Each message is composed like this (except Variable data):
1. 12 bit address field `0xABC`
2. 4 bit command type field `0x2`
3. 8 bit data field `0x45`
4. 8 bit inverted data field `0x3A`
```c
EXAMPLE: 0xABC2453A
EXAMPLE: 0xABC              2      45  3A
// Address^^^^  Command bits^  Data^^  ^^Inverted data
```

## Transmission start
Signals the start of transmission and contains the number of total messages to be sent.
```c
Command type value: 0x1
Data field: uint8_t

EXAMPLE: 0xABC106F9
EXAMPLE: 0xABC              1      06  F9
// Address^^^^  Command bits^  Data^^  ^^Inverted data
// Total messages to send: 6
```

## Strategy
Sends selected strategy as a number.
```c
Command type value: 0x2
Data field: uint8_t

EXAMPLE: 0xABC203FC
EXAMPLE: 0xABC              2      03  FC
// Address^^^^  Command bits^  Data^^  ^^Inverted data
// Selected strategy ID is 3.
```

## Variable header
Signals the start of a variable, sends variable type. *Type data is received, but ignored*
```c
Command type value: 0x3
Data field: uint8_t

EXAMPLE: 0xABC301FE
EXAMPLE: 0xABC              3      01  FE
// Address^^^^  Command bits^  Data^^  ^^Inverted data
// Variable type is 1 (long)
```

## Variable data
Sends the whole variable in raw bits. NOTE: since variable data takes up the whole message, no address, command and inverse data is sent/received.  
These messages MUST follow after variable header messages.
```c
Whole message: uint32_t

EXAMPLE: 0x000001A4
//         ^^^^^^^^ Variable data in HEX
// Variable decodes to 110100100 in BIN or 420 in DEC.
```

## Transmission End
Signals the end of a strategy and contains the number of total messages sent.
```c
Command type value: 0x6
Data field: uint8_t

EXAMPLE: 0xABC606F9
EXAMPLE: 0xABC              6      06  F9
// Address^^^^  Command bits^  Data^^  ^^Inverted data
// Total messages sent: 6
```

## Event
Contains event ID. Not a part of a strategy.
```c
Command type value: 0x4
Data field: uint8_t

EXAMPLE: 0xABC405FA
EXAMPLE: 0xABC              4      05  FA
// Address^^^^  Command bits^  Data^^  ^^Inverted data
// Event ID is 5.
```