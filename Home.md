Welcome to the linearStepper-Arduino wiki!

# Introduction
This Arduino library is use to drive stepper motor mounted on a linear device using either a belt & pulley or a thread shaft system. Main feature are :
* All the required operation are interrupt driven, all the functions are non blocking (they will return immediately after the call).
* Many motor could be driven by the lib at their own speed. The class is written so that only the created instance will take some space in the memory (i.e. you don't have to take care of that, simply create one object per motor, the memory management will be done by the compiler)
* Autocorrection of the position to avoid missing steps issues. One limit switch at each end of the linear device will correct the position each time the device reach an extrem position. This feature could be disable for calibration purpose
* Acceleration support : if the linear device should produce high force level, acceleration is recommanded to avoid missing steps. This could be done using dedicated functions.
* Optimized timing : all the critical timing parts have been optimized to allow perfect timing (reducting noise and vibrations, increasing motor torque). Variables are small integer to allow high speed computing, the inconvenient is that the resolution is lower than with float values (1 mm in position)
* Easy to use : the library has been written with a very simple interface, take a look at the description below and at the provided example.

# Hardware
The library required 4 Arduino pins : 
* A step pin, connected to the motor driver, each rising edge of this pin will trigger the driver to produce one step. This pin could be any free Arduino pin.
* A dir pin, connected to the motor driver, Low level on this pin will drive the motor to the fore position, high level will drive the motor to the aft position. This pin could be any free Arduino pin.
* 2 limit switches pin (see below). This pin should support pin change interrupt (PCINT pin)
The library is designed for stepper motor driver such as A4988 or similar. You can use many stepper driver, the only requirement is that step should occur only during a rising edge of the step pin. The library will put the step pin at low level immediately after that, to optimize interrupt routine timing.
A direction pin is required (to be connected to your driver), to inverse the movement of the motor. The library always assume that the aft position of the linear devide is 0, and the fore position is a value that you can set up in the lib (see below). If the motor rotate the wrong way when you send a command to go to the aft for example, please consider to invert wires on driver output phases.

![A4988 typical application diagram](https://raw.githubusercontent.com/akira215/linearStepper-Arduino/master/extras/A4988.png)

The image above show the A4988 typical application diagram. In our case, the step pin should be connected to the STEP input of the A4988, the dir pin to the DIR input. The motor should be connected to the OUT1A & OUT1B and the OUT2A & OUT2B. Take care to correctly connect one phase on OUT1A & OUT1B, while the other phase is connected to OUT2A & OUT2B. You can destroy the motor and/or the driver if wires are inverted. Anyhow, if you don't know the phases of your motor, you can check it using an ohmeter.
The other input of the A4988 (or other driver) are not driven by the library. You can either connect it to your Arduino board and drive it by your code (or reimplement the missing functionalities by derivate the `linearStepper` class) or hardware connect them, following the image below for example (!sleep & !reset should be put to high TTL level to operate the driver).

![A4988 typical application diagram](https://raw.githubusercontent.com/akira215/linearStepper-Arduino/master/extras/StepperHardware.png)

For more information about hardware of stepper driver, consult the datasheet of your driver.

In addition, two limit switches are required (one at each end of the linear device) to run the lib. 
The chosen pin should support change interrupts: 
 - 0n the Mega and Mega 2560 only the following can be used for RX: 10, 11, 12, 13, 14, 15, 50, 51, 52, 53, A8 (62), A9 (63), A10 (64), A11 (65), A12 (66), A13 (67), A14 (68), A15 (69).
 - On the Leonardo and Micro only the following can be used for RX: 8, 9, 10, 11, 14 (MISO), 15 (SCK), 16 (MOSI).
Please check the datasheet of your board for this limitation.
The limit switch should be grounded on one side, and the normally close position (NC) of the switch should be connected to the chosen pin of the Arduino board.

Microstepping operation have not been implemented in the library. There is no issue if you plan to drive your motor without microstepping change during execution, but if you plan to, you could either do it in your code (just change the ratio steps / mm each time you change the microstepping configuration), or simply derivate the `linearStepper` class.

# Install library
Just as all Arduino library, you should put all the file of the repository in your `arduino-x-x-x/libraries/` folder. Create a new directory (name it linearStepper for example) and copy the files. The best way to do this is to create a local repository in the new directory, and to clone the github repository of linearStepper-Arduino. That way, you will be able to update it just by pulling the new version.


# Getting started
At first, simply construct a dxl object 
`dxl dxlCom(&port);`
The only argument of the constructor is a pointer of the port to be used to communicate.
Take care thatin case of hardSerialDuplexSerial, instances are already constructed in `HardSerialDuplexSerial.cpp` (hdSerialx). Dir pin should be setup (using `hdSerialx.setDirPin(xx)`) **before** calling the begin method.
Then you will have to initiate the communication by 
`dxlCom.begin(57600);`
The argument is the baudrate of communication with the servo(s). Please check that the servo have been set up with the same baudrate.
Once this two steps done, all the method of the class could be called.

# Timings
At first, simply construct a dxl object 
`dxl dxlCom(&port);`
The only argument of the constructor is a pointer of the port to be used to communicate.
Take care thatin case of hardSerialDuplexSerial, instances are already constructed in `HardSerialDuplexSerial.cpp` (hdSerialx). Dir pin should be setup (using `hdSerialx.setDirPin(xx)`) **before** calling the begin method.
Then you will have to initiate the communication by 
`dxlCom.begin(57600);`
The argument is the baudrate of communication with the servo(s). Please check that the servo have been set up with the same baudrate.
Once this two steps done, all the method of the class could be called.

# Public Methods
*`linearStepper(const uint8_t stepPin, const uint8_t dirPin, const uint8_t foreLSPin, const uint8_t aftLSPin);`

*`~linearStepper();`

*`static uint8_t getNumOfInstances()`
This fuction return the number of motor already created. Could be compare to `MAX_INSTANCES` macro before creating a new one. If there is too much instance, the new instance will not be created (no compiler warning or error, the error will occure during execution phase).
*`void setAutoCorrect(bool enable = true);`
Should be disable only for calibration purpose
### void setMaxPosition(const uint16_t maxPosition); 
maxPosition in mm, min is always 0
### void setPosition(const uint16_t position);
If you know the current position of the motor
### bool setRatioStepPerMm(const float stepPerMm);
step per mm return false only if stepPerMm = 0
### void setSpeed(const uint8_t speed);             
speed in mm/s
### void setAccelerationDistance(const uint8_t distOfAccel);
Distance of acceleration in mm
### void gotoPosition(const uint16_t position);
absolute position (mm)
### void move(const int16_t offset);
Offset (mm) is relative to actual position (fore = positive, aft = negative)
### void stop(bool smooth = false);
### bool isMoving() const;
### uint16_t  getPosition() const;
### uint16_t  getMaxPosition() const;
Check after a `setMaxPosition()` call
### int32_t   getCurrentStep() const;
Only for information, it is not required
### uint8_t   getSpeed() const;
speed in mm/s : actual speed setting, it is NOT the present speed i.e. : it will return a speed even if the motor is stopped
### uint8_t   getAccelerationDistance() const;
### static inline void handle_PCINT_isr() __attribute__((__always_inline__));
Global static ISR routine. Public only for interrupt access handler.Shall not be called directly
### static inline void handle_Timer_isr() __attribute__((__always_inline__));
Global static ISR routine. Public only for interrupt access handler.Shall not be called directly
### unsigned long getDeltaTime();
DEBUG == 1 Debugging function. deltaTime is time ellapsed between two steps
### static volatile unsigned long currentTime;
DEBUG == 1
### static volatile unsigned long previousTime;
DEBUG == 1

# Macros
`#define MAX_INSTANCES` 
Shall be <=255 as the counter is define as uint8_t
`#define DEBUG` 
Used to debug timing using unsigned long getDeltaTime();
`#define MAX_POS`         

# Advanced settings
You can customize the library to drive other servo. It has been written for AX Dynamixel model, but shoul work with MX TTL series, except a few commands (PID control of MX series vs Compliance for AX series).
For convenience, all the adress register & protocol command have been put in a separate file `DynamixelArduinoConfig.h`. To tweak it with your servo, simply edit it, but take care of the value you enter : invalid address could drive to unpredictable results.

# Example : DynamixelMonitor

`DynamixelMonitor.ino` is provided with the library to illustrate how to use. To drive servo, open Serial Monitor in Arduino IDE and send command (upper part of the window):
  - `ID2` change PC operation to servo ID 2 for example
  - `ping` will ping servo (ID previously entered, by default PC will operate servo ID 1)
  - `action` will drive the reg command of the servo (see dynamixel doc)
  - `reboot` will reboot servo (ID previously entered, by default PC will operate servo ID 1)
  - `model` will return the servo model
  - `firmware` will return the servo firmware
  - `setID3` will set the servo ID (the one operated by the PC) to ID 3
  - `led1` will turn on the led ("led0" to turn off)
  - `move100` will move the servo to an angle of 100 (see dynamixel doc). It will also print the present position of servo during the movement.
  - `speed300` will set the speed to 300 (see dynamixel doc). Note that in DynamixelArduino lib provide a dxl::setGoalPositionAtSpeed(ID, position, speed) method
  - `torque20` will set up the servo torque to 20 (see dynamixel doc)
  - `voltage` will return the voltage of the servo (to be divided by 10 to get it in Volt)
  - `temperature` will return the temperature of the servo (in celsius)
  - `regmove100` will load an reg action. It has been provide to illustrate how to use advanced use of the lib (type 'action' to trigger the reg action)

All the command send in the serial monitor should be follow by a hit on the enter key. Please not that there is no space between command and arguments
The result of the command (including catching error) is return in the serial monitor.