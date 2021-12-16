# mbed Three Axis Table Project
**Team Members: Alan Simms**
**Georgia Institute of Technology**
Short demo here: 

## Table of Contents
* [Project Idea](https://github.com/Magiwarriorx/mbed_threeAxis/wiki/Home/#project-idea)
## Project Idea
The idea behind this project was to develop a mbed library to control a three axis table, and to prototype a table using said library. 

![Image of the assembled prototype](https://github.com/Magiwarriorx/mbed_threeAxis/blob/main/20211215_020530%20-%20Copy.jpg?raw=true)
Image of the final prototype. This specific prototype uses the mechanical hardware from a preexisting CNC machine, without using the CNC machine's electronics. 

The library assumes you are using a DRV8825/A4988 (or equivalent) stepper driver, and are using limit switches to zero your machine. The library also assumes the step ratio is identical for each axis.


![Block diagram](https://github.com/Magiwarriorx/mbed_threeAxis/blob/main/4180Project.png?raw=true)
Block diagram of the prototype's electronics. 

## Parts List


