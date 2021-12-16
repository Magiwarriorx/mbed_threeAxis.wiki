# mbed Three Axis Table Project

**Team Members: Alan Simms**

**Georgia Institute of Technology**

Short demo here: https://www.youtube.com/watch?v=7iJr4LJ9f08

## Table of Contents
* [Project Idea](https://github.com/Magiwarriorx/mbed_threeAxis/wiki#project-idea)
* [Parts List](https://github.com/Magiwarriorx/mbed_threeAxis/wiki#parts-list)
* [Schematic](https://github.com/Magiwarriorx/mbed_threeAxis/wiki#schematic)
* [Source](https://github.com/Magiwarriorx/mbed_threeAxis/wiki#source)
* [Future Direction](https://github.com/Magiwarriorx/mbed_threeAxis/wiki#future-direction)

## Project Idea
The idea behind this project was to develop a mbed library to control a three axis table, and to prototype a table using said library. The resulting prototype accepts commands over Bluetooth, accepts dimensions in inches, has support for command buffering, and has a theoretical resolution of ~0.0008" per step

![Image of the assembled prototype](https://github.com/Magiwarriorx/mbed_threeAxis/blob/main/20211215_020530%20-%20Copy.jpg?raw=true)
Image of the initial prototype. This specific prototype uses the mechanical hardware from a preexisting CNC machine, without using the CNC machine's electronics. 

The library assumes you are using a DRV8825/A4988 (or equivalent) stepper driver, and are using limit switches to zero your machine. The library also assumes the step ratio is identical for each axis.


![Block diagram](https://github.com/Magiwarriorx/mbed_threeAxis/blob/main/4180Project.png?raw=true)
Block diagram of the prototype's electronics. 

## Parts List

* Controller: [Mbed LPC1768](https://www.sparkfun.com/products/9564)
* LCD: [uLCD-144G2](https://www.sparkfun.com/products/11377)
* Buck converter: [mEZD71202A-G](https://www.mouser.com/ProductDetail/monolithic-power-systems-mps/mezd71202a-g/?qs=%252bdQmOuGyFcG69FWXDS3Mmg%3D%3D)
* Bluetooth: [Adafruit Bluefruit LE UART Friend](https://www.adafruit.com/product/2479)
* Stepper drivers*: [DRV8825 Stepper Motor Driver](https://www.zyltech.com/drv8825-stepper-motor-driver-module-3-4-or-5-pack/)
* Barrel jack: [DC Barrel Jack Adapter - Breadboard Compatible](https://www.sparkfun.com/products/10811)
* Power supply: [Tensility Corp. 16-00226 15v, 2.4A](https://www.digikey.com/en/products/detail/tensility-international-corp/16-00226/13235974)
* Wires: 22 gauge solid and stranded wire
* Capacitors: 47uF electrolytic capacitors
* Resistors: 10k ohm resistors
* CNC machine frame*: [Twotrees CNC 3018 Pro Router Kit](https://www.microcenter.com/product/640585/twotrees-cnc-3018-pro-router-kit) 

*note that the 3018's motherboard includes 3 breadboard compatible A4988 stepper drivers, which can be used in place of the DRV8825 drivers

## Schematic

Below is a block diagram. Please note the following: 
* If using a DRV8825 driver, "FAULT" can be left NC.
* On the A4988 driver, "FAULT" is instead "VCC LOGIC" and must be connected to logic high. There is no VCC LOGIC on the DRV8825.
* You must adjust the current limit for each stepper by adjusting the potentiometer on each driver board. Rotation direction, and exact calculation for the current limit, vary from manufacturer to manufacturer. For the linked DRV8825's specifically, the calculation seems to be VRef * 2 = Imax. Slightly rotating the potentiometers counterclockwise, from the 12 o'clock position to the 11 o'clock position, yields a VRef of 0.6 ~ 0.7, yielding an IMax of 1.2 ~ 1.4A.

![Circuit Schematic](https://github.com/Magiwarriorx/mbed_threeAxis/blob/main/CircuitSchematic.png?raw=true)

## Source

The below files are also uploaded to this repository.

### main.cpp

```
#include "mbed.h"
#include "rtos.h"
#include "uLCD_4DGL.h"
#include "string"
#include "threeAxis.h"

//Enable is active low.

//xStep, yStep, zStep, xDir, yDir, zDir, xEnable, yEnable, zEnable, stepRatio, xBound, yBound, zBound, xLimit, yLimit, zLimit
threeAxis table(p23, p25, p21, p24, p26, p22, p19, p18, p20, 0.0007925725, 11.5, 6.75, 1.75, p12, p14, p16);

//"Limit switches"
DigitalOut xLimit(p13);
DigitalOut yLimit(p15);
DigitalOut zLimit(p17);



//Global variables for main
Serial bluetooth(p28,p27);
uLCD_4DGL uLCD(p9,p10,p11);
DigitalOut actualLED(LED1);
Mutex LCD;
bool buffering;
Thread thread;
Thread thread2;

//Method to trip a "limit switch" if a signal is received over Bluetooth. 
//Used in a seperate thread while zero'ing methods are running
void raiseLimit(DigitalOut* arg){
        while(1){
            if(bluetooth.readable()){
                char temp;
                while(bluetooth.readable()){
                    temp = bluetooth.getc();
                }
                *arg = 1;
                break;
            }
        }
}

//Flushes the Bluetooth buffer
void bluetoothFlush(){
    char temp;
    while(bluetooth.readable()){
        temp = bluetooth.getc();
    }
}

//Takes command string, parses coordinate values, then determines whether to pass them in buffered mode or direct mode
void parseCoords(std::string coords){    
    
    int start = 0;
    int end = coords.find(',');
    

    float tempX = atof(coords.substr(start, end-start).c_str());

    
    start = end + 1;
    end = coords.find(',', start);

    float tempY = atof(coords.substr(start, end-start).c_str());
    
    start = end + 1;
    end = coords.length();
    float tempZ = atof(coords.substr(start, end-start).c_str());
    
    if(!buffering){
        table.goTo(tempX, tempY, tempZ);
    }
    else{
        table.addToBuffer(tempX, tempY, tempZ);
    }
    
}

//Thread to handle Bluetooth communication
void bluetooth_thread(){
    
    while(1) {
        std::string coords = "";
        Thread::wait(100);
        
        if (bluetooth.readable()){
            LCD.lock();
            uLCD.cls();
            LCD.unlock();
            while (bluetooth.readable()){
                
                char temp = bluetooth.getc();
                
                //z, b, and e are special command characters. z zeros the machine, b enables/disables buffering, and e enables/disables limtis
                if (temp == 'z'){
                    table.setZero();
                }
                else if(temp == 'b'){
                    buffering = !buffering;
                }
                else if(temp == 'e'){
                    table.setLimits(!table.getLimitsEn());
                }
                
                coords += temp;
            }
        
        //Prints LCD output depending on what was inputted.
        LCD.lock();
        
        //Prints coordinates
        if ((coords.find('z') == -1) && (coords.find('b') == -1) && (coords.find('e') == -1)){                
             uLCD.printf(coords.c_str());
             LCD.unlock();
             parseCoords(coords);
                
        }
        
        //Prints messages for special command characters. Also runs the buffer if buffering is ended.
        else{
                
             if (coords.find('z') != -1){
                 uLCD.printf("Zeroed!");
                 LCD.unlock();
             }
             else if (coords.find('b') != -1){
                 if (buffering){
                     uLCD.printf("Now buffering!");
                     LCD.unlock();
                 }
                 else if (!buffering){
                     uLCD.printf("Running buffer!");
                     LCD.unlock();
                     table.runBuffer();
                 }
             }
             else if (coords.find('e') != -1){
                 if (table.getLimitsEn()){
                     uLCD.printf("Limits enabled!");
                     LCD.unlock();
                 }
                 else if (!table.getLimitsEn()){
                     uLCD.printf("Limits disabled!");
                     LCD.unlock();
                 }
             }
        }
    }
        
        
}

}


int main() {
    //Y and Z axis direction inverted from X axis to get behavior that makes me happy (rewards = negative, forward = positive)
    table.invertY();
    table.invertZ();
    table.setWait(3);
    uLCD.baudrate(300000);
    wait(0.5);
    
    
    //Begin zeroing
    LCD.lock();
    uLCD.printf("Enter null value to begin X zero, anything else to skip");
    //Wait for Bluetooth input
    while(1){
        if(bluetooth.readable()){
            bluetoothFlush();
            break;
        }
    }

    uLCD.printf("\n");
    uLCD.printf("Enter null to stop");
    LCD.unlock();
    
    //Start LimitSwitch thread
    thread2.start(raiseLimit,&xLimit);
    Thread::wait(50);
    //Begin zeroing function
    table.zeroX();

    LCD.lock();
    uLCD.cls();    
    uLCD.printf("Enter null value to begin Y zero, anything else to skip");
    LCD.unlock();
    
    //Repeat process for Y and Z
    while(1){
        if(bluetooth.readable()){
            bluetoothFlush();
            break;
        }
    }
    
    LCD.lock();
    uLCD.printf("\n");
    uLCD.printf("Enter null to stop");
    LCD.unlock();
    
    thread2.start(raiseLimit,&yLimit);
    Thread::wait(50);
    table.zeroY();
    
    LCD.lock();
    uLCD.cls();    
    uLCD.printf("Enter null value to begin Z zero, anything else to skip");
    LCD.unlock();
    
    while(1){
        if(bluetooth.readable()){
            bluetoothFlush();
            break;
        }
    }
    
    LCD.lock();
    uLCD.printf("\n");
    uLCD.printf("Enter null to stop");
    LCD.unlock();
    
    
    thread2.start(raiseLimit,&zLimit);
    Thread::wait(50);
    table.zeroZ();
    
    //Ensure thread2 is killed
    thread2.terminate();
    LCD.lock();
    uLCD.cls();
    
    //Enable bounds checking, make sure the "limit switches" are set to low again
    table.setLimits(true);
    xLimit = 0;
    yLimit = 0;
    zLimit = 0;
        
    uLCD.printf("Waiting...");
    LCD.unlock();
    
    bluetoothFlush();
    
    //Begin Bluetooth thread
    thread.start(bluetooth_thread);
    
    //This probably can be removed to free up a thread
    while(1);
}
```

### threeAxis.h
```
class threeAxis{
    public:
        
        //Constructor
        threeAxis(PinName xStep, PinName yStep, PinName zStep, PinName xDir, PinName yDir, PinName zDir, PinName xEnable, PinName yEnable, PinName zEnable, float stepRatio, float xBound, float yBound, float zBound, PinName xLimit, PinName yLimit, PinName zLimit);
        
        //Accepts arguments in inches
        void goTo(float xVal, float yVal, float zVal);
        
        //Adds values to a buffer, to then be run when runBuffer is executed.
        void addToBuffer(float xVal, float yVal, float zVal);
        void runBuffer();
        
        //Sets current location to 0,0,0
        void setZero();
        
        //Sets current location on an axis to 0 for that axis
        void setZeroX();
        void setZeroY();
        void setZeroZ();
        
        //Reverses motion on a given axis until the limit switch is triggered
        void zeroX();
        void zeroY();
        void zeroZ();
        
        //Sets 1/2 the period of the step signal. Step signal held high for 1*waitPer ms, then low for 1*waitPer ms. Double check that values <3 do not cause skipped steps.
        //3 for "fastest", 5 for "slow", 10 for "molasses" 
        void setWait(int waitPer);
        
        //Sets positive/negative direction for the given axis, based upon argument value. 
        void setXdir(bool val);
        void setYdir(bool val);
        void setZdir(bool val);
        
        //Inverts the current direction on a given axis
        void invertX();
        void invertY();
        void invertZ();
        
        //Enables or disables limit enforcement, based on the argument
        void setLimits(bool val);
        
        //Returns the current state of limit enforcing
        bool getLimitsEn();
        
    protected:
    
        //Desired location
        int toX;
        int toY;
        int toZ;
        
        //Current location
        int currX;
        int currY;
        int currZ;
        
        //Step signals
        DigitalOut _xStep;
        DigitalOut _yStep;
        DigitalOut _zStep;
        
        //Direction signals
        DigitalOut _xDir;
        DigitalOut _yDir;
        DigitalOut _zDir;
        
        //Enable signals. Active low
        DigitalOut _xEnable;
        DigitalOut _yEnable;
        DigitalOut _zEnable;
        
        //Limit switch inputs
        DigitalIn _xLimit;
        DigitalIn _yLimit;
        DigitalIn _zLimit;
        
        //Global step ratio. inches/step
        float _stepRatio;
        
        //Maximum distance that can be traveled in a given axis
        float _xMax;
        float _yMax;
        float _zMax;
        
        bool limitsEnabled;
        
        bool defaultXdir;
        bool defaultYdir;
        bool defaultZdir;
        
        int wait;
        
        int bufferIndex;
        float buffer[][3];
};
```

### threeAxis.cpp
```
#include "mbed.h"
#include "threeAxis.h"
#include "rtos.h"


threeAxis::threeAxis(PinName xStep, PinName yStep, PinName zStep, PinName xDir, PinName yDir, PinName zDir, PinName xEnable, PinName yEnable, PinName zEnable, float stepRatio, float xBound, float yBound, float zBound, PinName xLimit, PinName yLimit, PinName zLimit)
: _xStep(xStep), _yStep(yStep), _zStep(zStep), _xDir(xDir), _yDir(yDir), _zDir(zDir), _xEnable(xEnable), _yEnable(yEnable), _zEnable(zEnable), _xLimit(xLimit), _yLimit(yLimit), _zLimit(zLimit)
{
    //Assigning variables
    _stepRatio = stepRatio;
    _xMax = xBound;
    _yMax = yBound;
    _zMax = zBound;

    
    //Enable pins are active low, so drive them high to keep them off for now
    _xEnable = 1;
    _yEnable = 1;
    _zEnable = 1;
    
    //Set default wait to 5
    wait = 5;
    
    //Set default directions
    defaultXdir = 0;
    defaultYdir = 0;
    defaultZdir = 0;
    
    //Assign default directions to current directions
    _xDir = defaultXdir;
    _yDir = defaultYdir;
    _zDir = defaultZdir;
    
    //Disable limits, set buffer index to 0
    limitsEnabled = false;
    bufferIndex = 0;
}

void threeAxis::addToBuffer(float xVal, float yVal, float zVal){
    
    //Add value to buffer
    buffer[bufferIndex][0] = xVal;
    buffer[bufferIndex][1] = yVal;
    buffer[bufferIndex][2] = zVal;
    
    //Index buffer by 1
    bufferIndex = bufferIndex + 1;
}

void threeAxis::runBuffer(){
    //Run from first buffer entry to last
    int i = 0;
    while(i < bufferIndex){
        goTo(buffer[i][0], buffer[i][1], buffer[i][2]);
        i = i+1;
    }
    
    bufferIndex = 0;
}

void threeAxis::invertX(){
    defaultXdir = !defaultXdir;
    _xDir = defaultXdir;
}

void threeAxis::invertY(){
    defaultYdir = !defaultYdir;
    _yDir = defaultYdir;
}

void threeAxis::invertZ(){
    defaultZdir = !defaultZdir;
    _zDir = defaultZdir;
}

void threeAxis::setZeroX(){
    toX = 0;
    currX = 0;
}

void threeAxis::setZeroY(){
    toY = 0;
    currY = 0;
}

void threeAxis::setZeroZ(){
    toZ = 0;
    currZ = 0;
}

void threeAxis::setZero(){
    this->setZeroX();
    this->setZeroY();
    this->setZeroZ();
}

void threeAxis::setWait(int waitPer){
    wait = waitPer;
}

void threeAxis::setXdir(bool val){
    defaultXdir = val;
    _xDir = val;
}

void threeAxis::setYdir(bool val){
    defaultYdir = val;
    _yDir = val;
}

void threeAxis::setZdir(bool val){
    defaultZdir = val;
    _zDir = val;
}

//Zeroing for X axis. Enable driver, set direction to negative, and step one at a time until limit switch tripped
//Then define that position as 0 (not actually necessary, no positional updates actually occuring while zeroing)
//Then disable driver
void threeAxis::zeroX(){
    _xEnable = 0;
    _xDir = !defaultXdir;
    
    while(!_xLimit){
        _xStep = 1;
        Thread::wait(wait);
        _xStep = 0;
        Thread::wait(wait);
    }
    
    this->setZeroX();
    _xEnable = 1;

}


//Zeroing for Y axis. Enable driver, set direction to negative, and step one at a time until limit switch tripped
//Then define that position as 0 (not actually necessary, no positional updates actually occuring while zeroing)
//Then disable driver

void threeAxis::zeroY(){
    _yEnable = 0;
    _yDir = !defaultYdir;
    
    while(!_yLimit){
        _yStep = 1;
        Thread::wait(wait);
        _yStep = 0;
        Thread::wait(wait);
    }
    
    this->setZeroY();
    _yEnable = 1;

}


//Zeroing for Z axis. Enable driver, set direction to negative, and step one at a time until limit switch tripped
//Then define that position as 0 (not actually necessary, no positional updates actually occuring while zeroing)
//Then disable driver

void threeAxis::zeroZ(){
    _zEnable = 0;
    _zDir = !defaultZdir;
    
    while(!_zLimit){
        _zStep = 1;
        Thread::wait(wait);
        _zStep = 0;
        Thread::wait(wait);
    }
    
    this->setZeroX();
    _zEnable = 1;

}

void threeAxis::setLimits(bool val){
    limitsEnabled = val;
}

bool threeAxis::getLimitsEn(){
    return limitsEnabled;
}

/*void threeAxis::goTo(float xVal, float yVal, float zVal){
    int xSteps = (int)xVal*_stepRatio;
    int ySteps = (int)yVal*_stepRatio;
    int zSteps = (int)zVal*_stepRatio;
    
    this->goToRaw(xSteps, ySteps, zSteps);
}*/


void threeAxis::goTo(float xVal, float yVal, float zVal){
    
    //Convert inches to # steps
    int xSteps = (int)(xVal/_stepRatio);
    int ySteps = (int)(yVal/_stepRatio);
    int zSteps = (int)(zVal/_stepRatio);
    
    
    //Assign # steps to desired location
    toX = xSteps;
    toY = ySteps;
    toZ = zSteps;
    
    //Bounds checking if bounds enabled
    if(limitsEnabled){
        if (toX > (int)(_xMax / _stepRatio)){
            toX = (int)(_xMax / _stepRatio);
        }
    
        if (toY > (int)(_yMax / _stepRatio)){
            toY = (int)(_yMax / _stepRatio);
        }
    
        if (toZ > (int)(_zMax / _stepRatio)){
            toZ = (int)(_zMax / _stepRatio);
        }
        
        if (toX<0){
            toX = 0;
        }
        
        if (toY<0){
            toY = 0;
        }
        
        if (toZ<0){
            toZ = 0;
        }
    }    
    
    //Define default difference between Step N and Step N-1 as potiive
    int xStepVal = 1;
    int yStepVal = 1;
    int zStepVal = 1;
    
    //Assign directions to positive by default
    _xDir = defaultXdir;
    _yDir = defaultYdir;
    _zDir = defaultZdir;
    
    //Calculate differrence between desired location and current location
    int x = toX - currX;
    int y = toY - currY;
    int z = toZ - currZ;
    

        
        
    //If any difference on any axis is not 0, begin setting up that axis' driver
    if (x != 0 || y != 0 || z != 0){
         
         //Enable X driver if difference between desired X and current X is greater than abs(0)
         if (x != 0){
             _xEnable = 0;
             
             //Check for negative difference (e.g. desired X < current X)
             if (x < 0){
                 //Invert X direction
                 _xDir = !defaultXdir;
                 //Invert x, so that the difference is positive
                 x = x* -1;
                 //Invert xStepVal, as this is what will be added to the value for current X location every step
                 xStepVal = xStepVal * -1;
             }
         }
        
         //Enable Y driver if difference between desired Y and current Y is greater than abs(0)
         if (y != 0){
             _yEnable = 0;
             
             //Check for negative difference (e.g. desired Y < current Y)
             if (y < 0){
                 //Invert Y direction
                 _yDir = !defaultYdir;
                 //Invert y, so that the difference is positive
                 y = y* -1;
                 //Invert yStepVal, as this is what will be added to the value for current Y location every step
                 yStepVal = yStepVal * -1;
             }
         }
         
         //Enable Z driver if difference between desired Z and current Z is greater than abs(0)
         if (z != 0){
             _zEnable = 0;
             
             //Check for negative difference (e.g. desired Z < current Z)  
             if (z < 0){
                 //Invert Z direction
                 _zDir = !defaultZdir;
                 //Invert z, so that the difference is positive
                 z = z* -1;
                 //Invert zStepVal, as this is what will be added to the value for current Z location every step
                 zStepVal = zStepVal * -1;
             }
         }
         
         //While any of the differences are positive, begin moving
         while (x > 0 || y > 0 || z > 0){
             
             //Check X difference, send step command, increment current location, and decrement difference
             if (x>0){
                 _xStep = 1;
                 x=x-1;
                 currX += xStepVal;
             }
             
             //Check Y difference, send step command, increment current location, and decrement difference
             if (y>0){
                 _yStep = 1;
                 y=y-1;
                 currY += yStepVal;
             }
             
             //Check Z difference, send step command, increment current location, and decrement difference
             if (z>0){
                 _zStep = 1;
                 z=z-1;
                 currZ += zStepVal;
             }
             
             //Wait for the global wait time
             Thread::wait(wait);
             
             //Set all step signals to low.
             _xStep = 0;
             _yStep = 0;
             _zStep = 0;
             
             //Wait for the global wait time before repeating
             Thread::wait(wait);
         }
     }
     
     //Disable all driver boards, set direction to positive
     _xEnable = 1;
     _yEnable = 1;
     _zEnable = 1;
     _xDir = defaultXdir;
     _yDir = defaultYdir;
     _zDir = defaultZdir;
     
}   

```


This build of the program is dependent on the mbed rtos library, revision 123:58563e6, and the mbed 4DGL-uLCD-SE library, revision 7:e39a44d. Below is a link to the mbed project using these libraries:

https://os.mbed.com/users/magiwarriorx/code/threeAxisTable/

Below is a link to the threeAxis library itself:

https://os.mbed.com/users/magiwarriorx/code/threeAxis/

## Future Direction
* Currently the prototype is making a very loud noise when running. I believe this is an issue with not providing the steppers with enough current, but I am hesitant to provide the motors with more current as I cannot find specs for the CNC machine's stepper motors. Further increasing the current available to each stepper may require a larger power supply, and potentially thicker gauge wire.

* Support for per-axis step ratios would be nice, as would a more accurate step-ratio value.

* Support for a generic tool object, to enable using the library to control real world CNC machines and 3D printers, would also be nice.

* Support for per-command speed values, instead of a singular global speed value, would enable finger control over the table.

* The code could stand to undergo several significant optimizations and improvements. 


```
Alan Simms
Georgia Institue of Technology
Last Updated: 12/16/21
```
