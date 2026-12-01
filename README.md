# Arduino SCARA Robot

A team-built SCARA prototype based on Dejan's [How To Mechatronics design](https://howtomechatronics.com/projects/scara-robot-how-to-build-your-own-arduino-based-robot/). We assembled the arm, uploaded the Arduino firmware, and selected a laser module to replace the reference gripper. Motor testing is the next milestone.

<img src="images/scara-assembly.png" alt="Team-built SCARA prototype showing the horizontal arm, vertical guide rods, and base" width="460">

## Build status

| Milestone | Status |
| --- | --- |
| Mechanical prototype | Assembled for bench testing |
| Arduino firmware | Uploaded to the board |
| Motor and homing checks | Pending |
| Motion accuracy and repeatability | Pending measurement |
| Laser end effector | Module selected, installation pending |

## How the reference design moves

Two rotary joints position the arm in the horizontal plane, a lead screw moves the assembly vertically, and a wrist joint rotates the end effector. The reference electronics use an Arduino Uno, a CNC shield, and four stepper drivers. The reference Processing interface supports joint-angle commands and Cartesian targets through forward and inverse kinematics.

## End-effector change

The reference design uses a servo gripper. Our team selected the pictured AENBUSLM laser module for the tool position. The “80W” marking is reproduced in the project notes as a label, with optical output still unverified. The current milestone covers motion testing with the module disconnected and off the robot.

## Project evidence

- [Build photos and design notes](docs/build.md)
- [Motion-platform bill of materials](hardware/README.md) and [downloadable CSV](hardware/bom.csv)
- [Printed parts and reference CAD](cad/README.md)
- [Reference software and controls](references/software.md)
- [Motor commissioning log](docs/commissioning.md)

## Credits and source files

Dejan's [original build guide](https://howtomechatronics.com/projects/scara-robot-how-to-build-your-own-arduino-based-robot/) provides the reference CAD, electronics, Arduino sketch, and Processing interface. This repository contains the team's build photos and project documentation. The exact Arduino sketch uploaded during the build was unavailable when this repository was prepared.
