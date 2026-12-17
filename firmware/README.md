| Component | Responsibility |
| --- | --- |
| RobotService | Dispatch events and coordinate navigation, recovery and shooting |
| DeadRobotHSM | Scan for the infrared beacon and approach the opponent |
| LocateTower | Follow the boundary and respond to a tower banner |
| CollisionHSM | Back away, turn and find the boundary again |
| ShootTowerHSM | Stage a ball, control the flywheel and confirm the feed |

Record the MPLAB X project, compiler version, board mapping and required framework version alongside the source. Keep generated build output out of version control.
