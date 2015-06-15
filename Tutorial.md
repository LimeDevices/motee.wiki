MOTEE Tutorial
==============
There are varius possible backends for the library, for avr, stm, rpi. All of them could be used with frontend library in C, (see directiories in repository), thus making code as portable as possible (all you need to change when migrating to other platform is to change `i2c.h`, `i2c.c` and `utils.h`). Version for arduino uses files for avr and pack them into nicer c++ interface, thus being very similar to it. This tutorial focuses on explaining basic usage of each frontend library (for c and for arduino).
MOTEE library for avr

##Tutorial for C
####Initialization
First, we have to initialize our library, by calling:
```c
moteeInit();
```
than, we can search for availible devices (this isn't 
mandatory, but may be usefull for debugging purpouses, i.e
if `moteeSearch()` was called, some function will return errors
after using them on not discovered device).
So, assuming that we have a motor with id 3
(to learn more about ids read general README for MOTEE)
we can do as follow:
```c
moteeSearch();
if (motee_found[3] == false) {
    //our device wasn't found, signalize an error and exit
    turnErrorLedOn();   //our function that turns error led on ;)
    _delay_ms(10000);   //wait some time
    return 1;
}
```
Remember to wait at least 60us after turing on power
before sending any messages to MOTEE.

####Speed control
Speed can be controlled with 6-bits precision, but since first 5
positions are reserved we can set speed in range from 6 to 63. When
choosing speed, we have to give target motor's id (number from 0 to 8),
direction (MOTEE\_FORWARD, or MOTEE\_REVERSE) and speed (as a number).
Continuing previus example, to make our motor rotating forward with
full speed we have to write:
```c
moteeSetSpeed(3, MOTEE_FORWARD, 63);
```
to make it turning in other direction with only half speed:
```c
moteeSetSpeed(3, MOTEE_REVERSE, 30);
```
There is also other, shortet functions that takes sign of speed to indicate 
direction. To do the same using that function we can write:
```c
moteeSetSpeedS(3, 63);
```
and
```c
moteeSetSpeedS(3, -30);
```
Sometimes it's usefull to reverse default direction, for example when
we have two motors, that are supposed to rotate in the same direction, but 
they aren't. It's much easier, to write:
```c
moteeReverse(3, true);
```
only once, and than use device like it was connected in other direction than
always manually invert the direction.

####Stopping
There are two possible ways of stopping the device. The first one is 
simple turning off motor and putting it in low-powered mode:
```c
moteeStandby(3);
```
The second one is blocking device (motor will be prevented from rotating) 
with:
```c
moteeBrake(3);
```
####Fault control
Sometimes something can go wrong with the device, and it is usefull to
check what happend. We can obtain fault register, which bits (if set) can
inform as about what happend:
```c    
uint8_t fault;
moteeReadFault(3, &fault);

if (fault & (1<<MOTEE_FAULT)) {
    //set if any fault occures

    if (fault & (1<<MOTEE_FAULT_OCP)) {
    //ovecurrent event
    }

    if (fault & (1<<MOTEE_FAULT_UVLO)) {
    //udervoltage lockout
    }

    if (fault & (1<<MOTEE_FAULT_OTS)) {
    //overtemperature condition
    }

    if (fault & (1<<MOTEE_FAULT_LIMIT)) {
    //extended current limits event
    }
}
```
After reading fault register it's good to clear it (so future errors won't
be mixed with current):
```c
moteeClearFault(3);
```
####Soft speed control
Sometimes we want to change speed slowly, step by step. With MOTEE's library it's very easy to do.
There are two possible ways of doing that, the first one is to call `moteeSoftBlockingSet`, this function changes
speed in time, updating it each 100ms. So, we can change our speed to 63 in 5 seconds writing:
```c
moteeSoftBlockingSet(3, MOTEE_FORWARD, 63, 5000);
```
This function is blocking, so our program will stop for 5 seconds during it's execution. To use a non-blocking soft speed
changing we have to use `moteeSoftSet` in combination with `moteeSoftUpdate`. Usage of`moteeSoftSet` is similar to 
`moteeSoftBlockingSet` but it doesn't block and actually change speed. To make it we have to update change by calling 
`moteeSoftUpdate` in a loop or timer. For example, if our TIMER0 runs with frequency 100hz we can use it as
follows:
```c
uint32_t counter = 0;
//timer runs each 10ms, let's say that we want to update speed each 50ms
ISR(TIMER0_COMP_vect) {
    if (counter >= 5) {
        //this part will be done each 50ms
        counter = 0;
        moteeSoftUpdate(50);
    } 
    counter ++;
}
```
and then use
```c
moteeSoftSet(3, MOTEE_FORWARD, 63, 1000);
```
to change speed to 63 in 1s, and do everything in 'background'.


##Tutorial for Arduino
####Before we start
First thing we have to do is to initialize the library, it's done by calling:
```c++
Motee::begin();
```
then we have to create Motee object that will reference to our device. Let's say we have on motor with
id 3, to create an object:
```c++
Motee motor(3);
```
If we want our motor to be reversed we can do:
```c++
Motee motor(3, true);
````
This also can be changed by `motor.setReverse(true)` in future.

Remember, that all settings are applied directly to the device, so if we would create two objects refering to
the same device all changes would affect all instances of Motee class:
```c++
Motee motor(3, true);
Motee device(3);

//this doesn't work as desierd, because second creation of Motee object overrided our settings.
motor.setSpeed(Motee::FORWARD, 40);
```
####Speed control
It's really simple, just use apropiate function with direction (Motee::FORWARD or Motee::REVERSED) and speed (positive integer value in range <6; 63>). So, assuming we have `motor` from above:
```c++
//maximum speed in 'forward' direction
motor.setSpeed(Motee::FORWARD, 63); 

//only half in opposite
motor.setSpeed(Motee::REVERSED, 30);
```
There is also signed version of this function, where sign of speed indicates the direction. This code and one above mean the same:
```c++
motor.setSpeed(63);
motor.setSpeed(-30);
```
####Stopping
To power off motor use:
```c++
motor.setStandby();
```
and to enter brake mode:
```c++
motor.setBrake();
```