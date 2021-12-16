# mbed Three Axis Table Project
**Team Members: Alan Simms**
**Georgia Institute of Technology**
Short demo here: 

## Table of Contents
* [Project Idea](https://github.com/Magiwarriorx/mbed_threeAxis/wiki/Home/#project-idea)
* [Parts List](https://github.com/Magiwarriorx/mbed_threeAxis/wiki/Home/#parts-list)

## Project Idea
The idea behind this project was to develop a mbed library to control a three axis table, and to prototype a table using said library. 

![Image of the assembled prototype](https://github.com/Magiwarriorx/mbed_threeAxis/blob/main/20211215_020530%20-%20Copy.jpg?raw=true)
Image of the final prototype. This specific prototype uses the mechanical hardware from a preexisting CNC machine, without using the CNC machine's electronics. 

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
* You must adjust the current limit for each stepper by adjusting the potentiometer on each driver board. Rotation direction, and exact calculation for the current limit, vary from manufacturer to manufacturer. For the linked DRV8825's specifically, the calculation seems to be VRef * 2 = Imax. Slightly rotating the potentiometers counterclockwise, from the 12 o'clock position to the 11 o'clock position, yields a VRef of 0.6~0.7, yielding an IMax of 1.2~1.4A.

![Circuit Schematic](https://github.com/Magiwarriorx/mbed_threeAxis/blob/main/CircuitSchematic.png?raw=true)
