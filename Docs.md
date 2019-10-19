##### *constructor* RMDecode()
Constructs the object, does nothing else.
```c
RMDecode robomote();
```
<br />
<br />

###### *void* RMDecode.begin()
Enabled IR receiving, interrupt and timer. Can be called multiple times.
```c
robomote.begin();
```
<br />
<br />

###### *void* RMDecode.stop()
Stops IR receiving, interrupt and timer. Can be called multiple times. Useful if you don't want interrupts messing with your program.
```c
robomote.stop();
```
<br />
<br />

###### *bool* RMDecode.decode()
Call this in a loop to check for IR signals. IR receiver must be enabled. Returns true if a valid signal with a strategy is received and decoded.
```c
robomote.decode();
```
<br />
<br />

###### *uint8_t* RMDecode.getStrategy()
Returns selected strategy. Max range from 0 to 256*, but RoboMote is not capable of opening that many strategies so don't worry :)*
```c
int selectedStrategy = robomote.getStrategy();
```
<br />
<br />

###### *uint8_t* RMDecode.getVarCount()
Returns variable count. Maybe useful if you want to loop through them. Max range from 0 to 256*, but RoboMote is not capable of opening that many variables so don't worry :)*
```c
int totalVariables = robomote.getVarCount();
```
<br />
<br />

###### *bool* RMDecode.getBool(uint8_t index)
Returns bool variable at *index*.
```c
bool myBool = robomote.getBool(0);
```
<br />
<br />

###### *long* RMDecode.getInt(uint8_t index)
Returns long variable at *index*.
```c
long myBool = robomote.getInt(0);

int myBool = robomote.getInt(0); // If your variable doesn't exceed int limits.
```
<br />
<br />

##### *float* RMDecode.getFloat(uint8_t index)
Returns float variable at *index*.
```c
float myFloat = robomote.getFloat(0);

double myDouble = robomote.getFloat(0); // If you prefer writing double. Makes no difference in Arduino.
```
