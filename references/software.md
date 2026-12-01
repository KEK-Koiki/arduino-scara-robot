# Reference software and controls

[Download the original Arduino and Processing examples from How To Mechatronics](https://howtomechatronics.com/download/scara-robot-arduino-and-processing-codes/).

| Component | Role in the reference project |
| --- | --- |
| Processing interface | Accepts joint angles or planar Cartesian targets and sends commands over serial |
| ControlP5 | Supplies the Processing sliders, buttons, and text fields |
| Arduino sketch | Reads the serial message, converts joint targets to step counts, drives the motors, and handles homing and stored moves |
| AccelStepper | Supplies stepper positioning and speed control |

The serial message carries save and run flags, J1 and J2 angles, wrist angle, Z position, the legacy gripper value, speed, and acceleration. The legacy field belongs to the reference software. The team reports that the Arduino upload is complete. The exact team sketch and motor test results are pending publication.

For a planar two-link arm, with angles measured from the positive X axis and the elbow angle relative to the first link, the forward model is:

- x = L1 cos(J1) + L2 cos(J1 + J2)
- y = L1 sin(J1) + L2 sin(J1 + J2)

Z is controlled independently by the lead screw. Wrist rotation sets tool orientation. The tutorial also notes flex at the plastic base and backlash in the belts. The team's commissioning log tracks return-to-position measurements so these effects can be evaluated on this build.

[Reference circuit, kinematics, and code walkthrough](https://howtomechatronics.com/projects/scara-robot-how-to-build-your-own-arduino-based-robot/)
