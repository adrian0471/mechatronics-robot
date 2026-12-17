# PIC32 firmware

This folder is reserved for the reviewed C source and headers that belong to the final robot build. The software report describes revision 62f5a82. Keep experimental bench variants separate from the integrated firmware.

| Component | Responsibility |
| --- | --- |
| RobotService | Dispatch events and coordinate navigation, recovery and shooting |
| DeadRobotHSM | Scan for the infrared beacon and approach the opponent |
| LocateTower | Follow the boundary and respond to a tower banner |
| CollisionHSM | Back away, turn and find the boundary again |
| ShootTowerHSM | Stage a ball, control the flywheel and confirm the feed |

Record the MPLAB X project, compiler version, board mapping and required framework version alongside the source. Keep generated build output out of version control.
