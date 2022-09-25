Welcome to the Robot_2021 wiki!

# Game Analysis

# Design Process

# Control Systems

# Programming the CAN Bus
## Motor Controllers Used
### VictorSPX
* Phoenix’s documentation: https://docs.ctre-phoenix.com/en/latest/index.html
* Using Phoenix with RoboRio: https://docs.ctre-phoenix.com/en/latest/ch06_PrepRobot.html
* Software Examples: https://github.com/CrossTheRoadElec/Phoenix-Examples-Languages/tree/master/Java%20General
* Java API Doc: http://www.ctr-electronics.com/downloads/api/java/html/index.html

### Spark MAX
* Software Resources: https://www.revrobotics.com/software/

## Quick Start to Programming CTRE (Victor/Talon)
* Download and install [Phoenix software and libraries](https://docs.ctre-phoenix.com/en/latest/ch05_PrepWorkstation.html) for the system OS
  * Need to have the Third-party vendor libraries in the vendordeps directory 
* [Add third party libraries to VS Code](https://docs.ctre-phoenix.com/en/latest/ch05a_CppJava.html)
* Write the software, assign CAN IDs to the VictorSPX Objects
* [Configure ](https://docs.ctre-phoenix.com/en/latest/ch06_PrepRobot.html)and use the Phoenix software to [program those CAN IDs](https://docs.ctre-phoenix.com/en/latest/ch08_BringUpCAN.html) into the corresponding Controllers
* Deploy and test the software
* Troubleshoot

## FRC CAN Bus Reference Information
* WPI Lib CAN Information: https://docs.wpilib.org/en/stable/docs/software/can-devices/index.html
* Third Party: https://docs.wpilib.org/en/stable/docs/software/can-devices/third-party-devices.html

### Dead Links
* FRC CAN ID Specs: https://media.screensteps.com/attachment_assets/assets/002/527/448/original/FRC_CAN_Device_Specifications.docx
* CAN Class https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/CAN.html
* CAN Session Mix: https://first.wpi.edu/FRC/roborio/release/docs/cpp/CANSessionMux_8h_source.html
* Using Arduino: https://www.chiefdelphi.com/t/third-party-can-bus-connector-to-roborio/363975