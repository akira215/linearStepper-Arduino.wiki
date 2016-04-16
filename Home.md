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
In addition, two limit switches are required (one at each end of the linear device) to run the lib. 
The chosen pin should support change interrupts: 
 - 0n the Mega and Mega 2560 only the following can be used for RX: 10, 11, 12, 13, 14, 15, 50, 51, 52, 53, A8 (62), A9 (63), A10 (64), A11 (65), A12 (66), A13 (67), A14 (68), A15 (69).
 - On the Leonardo and Micro only the following can be used for RX: 8, 9, 10, 11, 14 (MISO), 15 (SCK), 16 (MOSI).
Please check the datasheet of your board for this limitation.
The limit switch should be grounded on one side, and the normally close position (NC) of the switch should be connected to the chosen pin of the Arduino board.


![Dynamixel Arduino harware connection](https://raw.githubusercontent.com/akira215/DynamixelArduino/master/images/DynamixelArduino_bb.png)


Microstepping operation have not been implemented in the library. There is no issue if you plan to drive your motor without microstepping change during execution, but if you plan to, you could either do it in your code (just change the ratio steps / mm each time you change the microstepping configuration), or simply derivate the `linearStepper` class.

![MAX485 hardware connection](https://raw.githubusercontent.com/akira215/DynamixelArduino/master/images/Max485Schematic.jpg)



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
### unsigned short getError() const 
return the error of the last communication (Tx or Rx). The error could be test using mask`(getError() & DXL_ERR_VOLTAGE)`. Check the constant documentation to understand error code.
### unsigned short ping(const byte  ID) 
ping the servo specified by ID. The return value is the error (same as getError()). To check if the communication is available for servo ID 1, do `if(dxlCom.ping(1) == DXL_ERR_SUCCESS)`.
### unsigned short action(const byte  ID)
Execute action written in REG_WRITE servo register. This allow you to write several action in the REG_WRITE servo register and then trigger is using this method. See Dynamixel protocol documentation. The return value is the error code.
### unsigned short reset(const byte  ID)
Reset the servo to factory default setting. The return value is the error code. Take care that the ID of the servo will be set back to 1 after that operation
### unsigned short reboot(const byte  ID)
Reboot the servo. The return value is the error code.
### unsigned short readModelNumber(const byte ID)
The return value is the model number (two bytes value). You can check the error by calling `dxlCom.getError()` just after this instruction.
### byte readFirmware(const byte ID)
The return value is the firmware of the servo (one bytes value). You can check the error by calling `dxlCom.getError()` just after this instruction.
### unsigned short setId(const byte  ID, const byte newID)
The return value is the error code. The ID of the servo will be set to newID
### byte  readId(const byte ID)
The return value is the ID of the servo. It is not useful, you should prefer `dxl::ping()` method which is faster.
### unsigned short setBaudRate(const byte  ID, const byte baudRate)
The return value is the error code. Take care that baudrate **it is not** the baudrate in bps. Check the Dynamixel protocol documentation for more information.
### byte  readBaudRate(const byte ID)
The return value is the baudrate, check Dynamixel protocol documentation to convert this value in bps.
### unsigned short setReturnDelayTime(const byte  ID, const byte returnDelayTime)
The return value is the error code. The return delay time is the delay between last packet is received by the servo and its answer. Check Dynamixel protocol documentation for more information.
### byte readReturnDelayTime(const byte ID)
The return value is the current return delay time of the servo.
### unsigned short setCWAngleLimit(const byte  ID, const unsigned short angle)
The return value is the error code. This method restrict the allowable angle of the servo. As it is written in servo EEPROM, it will stay even if the servo is shutdown. Chack Dynamixel documentation to convert angle value to degrees.
### unsigned short setCCWAngleLimit(const byte  ID, const unsigned short angle)
Same method as above, except that it will restrict CounterClockWise angle.
### unsigned short readCWAngleLimit(const byte ID)
The return value is the current ClockWise angle limit of the servo.
### unsigned short readCCWAngleLimit(const byte ID)
The return value is the current CounterClockWise angle limit of the servo.
### unsigned short setMaxTemperature(const byte  ID, const byte maxTemperature)
The return value is the error code. The servo will go to Alarm if it temperature run over the value set by this method
### byte readMaxTemperature(const byte ID)
The return value is the max temperature store in the servo EEPROM.
### unsigned short setMinVoltage(const byte  ID, const byte minVoltage)
The return value is the error code. It set the min voltage of the servo. If the power supply ran down this value, servo will set an Alarm. Voltage should be the value in Volt x 10.
### byte readMinVoltage(const byte ID)
The return value is the min voltage. You should divided it by 10 to get it in Volt. 
### unsigned short setMaxVoltage(const byte  ID, const byte maxVoltage)
Same as setMinVoltage, for max value.
### byte readMaxVoltage(const byte ID)
Same as readMinVoltage, for max value.
### unsigned short setMaxTorque(const byte  ID, const unsigned short maxTorque)
The return value is the error code. It set the max torque of the servo. If the load is greater than this value, servo will run to Alarm. Check Dynamixel documentation to convert the torque in physical units.
### unsigned short readMaxTorque(const byte ID)
The return value is the max torque set in the servo. Check Dynamixel documentation to convert the torque in physical units.
### unsigned short setStatusReturnLevel(const byte  ID, const byte Status)
The return value is the error code. The status is the way of the servo to communicate with the PC. (0 : No return against all commands (Except PING Command), 1 : Return only for the READ command,2 : Return for all commands). The library will not check the status return level and will rise error if servo doesn respond.
### byte readStatusReturnLevel(const byte ID)
The return value is status return level of the servo (explained hereabove).
### unsigned short setAlarmLed(const byte  ID, const byte Status)
The return value is the error code. Check Dynamixel documentation to understand the status value (different error will turn on the embedded led).
### byte readAlarmLed(const byte ID)
The return value is the current status. Check Dynamixel documentation to understand the status value. 
### unsigned short setAlarmShutdown(const byte  ID, const byte Status)
The return value is the error code. The status argument is the same as for the AlarmLed.
### byte readAlarmShutdown(const byte ID)
The return value is the current status. Check Dynamixel documentation to understand the status value.
### unsigned short setTorqueEnable(const byte  ID, const bool Status)
The return value is the error code. The servo will not move until Status is set to true.
### bool readTorqueEnable(const byte ID)
The return value is the current torque status.
### unsigned short setLedEnable(const byte  ID, const bool Status)
The return value is the error code. If Status is true, the embedded led will turn on.
### bool readLedEnable(const byte  ID)
The return value is the status of the embedded led. (true : led is on, false : led is off)
### unsigned short setCWComplianceMargin(const byte  ID, const byte margin)
The return value is the error code. Check Dynamixel documentation to understand compliance margin & slope.
### byte readCWComplianceMargin(const byte ID)
Check Dynamixel documentation to understand compliance margin & slope.
### unsigned short setCCWComplianceMargin(const byte  ID, const byte margin)
The return value is the error code. Check Dynamixel documentation to understand compliance margin & slope.
### byte readCCWComplianceMargin(const byte ID)
Check Dynamixel documentation to understand compliance margin & slope.
### unsigned short setCWComplianceSlope(const byte  ID, const byte slope)
The return value is the error code. Check Dynamixel documentation to understand compliance margin & slope.
### byte readCWComplianceSlope(const byte ID)
Check Dynamixel documentation to understand compliance margin & slope.
### unsigned short setCCWComplianceSlope(const byte  ID, const byte slope)
The return value is the error code. Check Dynamixel documentation to understand compliance margin & slope.
### byte readCCWComplianceSlope(const byte ID)
Check Dynamixel documentation to understand compliance margin & slope.
### unsigned short setGoalPosition(const byte ID, const short Position)
The return value is the error code. Set the position to be reach by the servo. If the torque is enable, the servo will start to move as soon as it will receive the instruction.
### unsigned short setGoalPositionAtSpeed(const byte ID, const short Position, const short Speed)
The return value is the error code. This method is provided for convenience.It act exactly like `dxlCom.setMovingSpeed(1,xxx); dxlCom.setGoalPosition(1,xxx);`, except that the communication is a little faster with this method. Check Dynamixel documentation to convert angle argument to degrees.
### unsigned short setMovingSpeed(const byte ID, const short Speed)
The return value is the error code. This method set the moving speed of the servo. The servo will keep this speed unless it is rebooted, turn off, or another speed is set. Check Dynamixel documentation to convert value in physical unit.
### unsigned short setTorqueLimit(const byte ID, const short torque)
The return value is the error code. This method set the torque of the servo. The servo will keep this torque unless it is rebooted, turn off, or another torque is set.Check Dynamixel documentation to convert value in physical unit.
### unsigned short readPresentPosition(const byte ID)
The return value is the present position of the servo. Check Dynamixel documentation to convert value in physical unit.
### unsigned short readPresentSpeed(const byte ID)
The return value is the present speed of the servo. Check Dynamixel documentation to convert value in physical unit.
### unsigned short readPresentLoad(const byte ID)
The return value is the present load of the servo. Check Dynamixel documentation to convert value in physical unit.
### byte readVoltage(const byte ID)
The return value is the present voltage of the servo. Divided the result by 10 to get it in Volt.
### byte readTemperature(const byte ID)
The return value is the present temperature of the servo in Celsius.
### bool isRegistered(const byte ID)
If the return is true, the servo has some instruction in REG_REGISTER. To trigger it, call `dxl::action(ID)`
### bool isMoving(const byte ID)
If the return is true,the servo is moving.
### unsigned short setEEPROMLock(const byte ID, const bool lock)
The return value is the error code. when set to true, no writing in EEPROM will be allow. To reset it, simply call the function with false argument. Alternalively, as this register is store in servo RAM, simply turn off the servo and turn it on again (or reboot it).
### bool isEEPROMLock(const byte ID)
Return if EEPROM lock is activated or not.
### unsigned short setPunch(const byte  ID, const unsigned short current)
The return value is the error code.The punch value drive the way the servo keep its position in the compliance margin (current drive). Check Dynamixel documentation for more information.
### unsigned short readPunch(const byte ID)
Return the punch value. Check Dynamixel documentation for more information.

# Low level public methods
### unsigned short readDxlWord(const byte ID, const byte dxlAddress)
### byte readDxlByte(const byte ID, const byte dxlAddress)
### unsigned short readDxl(const byte ID, const byte dxlAddress, byte *result, const byte nByteToBeRead); 
Read operation will be stored in result
### unsigned short writeDxl(const byte ID, const byte dxlCommand, const byte *params, const byte nByteToBeWritten)
### unsigned short writeDxlData(const byte ID, const byte dxlAddress, const byte *params, const byte nByteToBeWritten)
### unsigned short writeDxlRegData(const byte ID, const byte dxlAddress, const byte *params, const byte nByteToBeWritten )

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