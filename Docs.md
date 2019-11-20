##### *constructor* RMDecode()
Constructs the object, does nothing else.
```c
RMDecode robomote(uint8_t pin);
```
<br />

###### *void* RMDecode.begin()
Enabled IR receiving, interrupt and timer. Can be called multiple times.
```c
robomote.begin();
```
<br />

###### *void* RMDecode.stop()
Stops IR receiving, interrupt and timer. Can be called multiple times. Useful if you don't want interrupts messing with your program.
```c
robomote.stop();
```
<br />

###### *uint8_t* RMDecode.decode(uint8_t mode)
Call this in a loop to check for IR signals. IR receiver must be enabled. Argument is the mode number you want to receive. Returns received mode number if a valid signal with a strategy is received and decoded.

Possible modes:
 - 1 - Strategy only mode. You will only receive strategy messages with this.
 - 2 - Event only mode. You will only receive events with this.
 - 3 - Strategy mode. You will receive both (strategies and events) with this mode.

Same numbers are returned when a message is received. 0 if no message is received.
```c
int msgType = robomote.decode(3);
```
<br />

###### *uint8_t* RMDecode.getStrategy()
Returns selected strategy. Max range from 0 to 256*, but RoboMote is not capable of opening that many strategies so don't worry :)*
```c
int selectedStrategy = robomote.getStrategy();
```
<br />

###### *uint8_t* RMDecode.getEvent()
Returns received event number. Max range from 0 to 256. 0 means no event.
```c
int eventId = robomote.getEvent();
```
<br />

###### *bool* RMDecode.isStrategy()
Returns true if the last message was a strategy. ⚠️ NOT TESTED ⚠️
```c
bool strategyLoaded = robomote.isStrategy();
```
<br />

###### *bool* RMDecode.isEvent()
Returns true if the last message was an event. ⚠️ NOT TESTED ⚠️
```c
bool eventReceived = robomote.isEvent();
```
<br />

###### *uint8_t* RMDecode.getVarCount()
Returns variable count. Maybe useful if you want to loop through them. Max range from 0 to 256*, but RoboMote is not capable of opening that many variables so don't worry :)*
```c
int totalVariables = robomote.getVarCount();
```
<br />

###### *bool* RMDecode.getBool(uint8_t index)
Returns bool variable at *index*.
```c
bool myBool = robomote.getBool(0);
```
<br />

###### *long* RMDecode.getInt(uint8_t index)
Returns long variable at *index*.
```c
long myBool = robomote.getInt(0);

int myBool = robomote.getInt(0); // If your variable doesn't exceed int limits.
```
<br />

##### *float* RMDecode.getFloat(uint8_t index)
Returns float variable at *index*.
```c
float myFloat = robomote.getFloat(0);

double myDouble = robomote.getFloat(0); // If you prefer writing double. Makes no difference in Arduino.
```
