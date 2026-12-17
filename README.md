# Autonomous mechatronics robot

**UC Santa Cruz · ECE 118 · Team 10 · Fall 2026**  
PIC32 / Uno32 · Embedded C · Analog electronics · Event-driven control

Our team had ten weeks to build a robot that could find a stationary opponent, follow a boundary line and launch ping-pong balls through marked tower openings. I worked on the control firmware, analog signal conditioning and integration testing.

**[Robot demo · Part 1](media/robot-demo.mp4)** &nbsp; · &nbsp; **[Part 2](media/robot-run.mp4)** &nbsp; · &nbsp; [Firmware guide](firmware/) &nbsp; · &nbsp; [All media](media/)

<p align="center">
  <img src="media/robot-main.png" width="47%" alt="Team CAD model with the hopper above the frame and indexer at the side">
  <img src="media/robot-rear.png" width="47%" alt="Rear of the robot model">
</p>

*Two views of our team’s CAD model. The hopper sits above the drive base and the indexer meters balls into the flywheel.* [View the underside](media/robot-below.png)

The 39-second run is split into two silent clips. Download the MP4 files if the GitHub preview is unavailable.

## How the robot makes decisions

A top-level service hands events to the active state machine. Each timer event carries an ID, so a sensor poll can run while a motor is turning. The indexer can stage a ball while the drivetrain follows the line.

```mermaid
flowchart TD
  S[Beacon search] -->|Opponent sequence complete| N[Follow line]
  N -->|Banner and ball ready| A[Align and brake]
  N -->|Bumper| C[Collision recovery]
  A -->|Bumper| C
  C -->|Line found| N
  A -->|Aligned| F[Spin up and feed]
  F -->|Feed complete or failed| N
```

| Input | Decision | Response |
| --- | --- | --- |
| IR receiver on V4 | Compare a rolling average with the sweep peak | Reacquire the beacon heading and approach |
| Floor sensor on Y05 | Detect a change in the line signal | Alternate forward drive and a clockwise pivot |
| Side sensor on Y03 | Accept a filtered banner with a ball ready | Advance to align, brake and begin the shot |
| Bumper | Prioritize contact during navigation | Reverse, turn and arc back to the line |
| Ball sensor on Y04 | Require eight blocked readings in ten samples | Pause the indexer until a shot is requested |

## What I debugged

The banner sensor worked in isolation, but the robot sometimes drove past a tower after a collision. A serial trace showed the signal going low. An eight-second software holdoff in that revision suppressed the event. Testing the input separately from the state machine helped isolate the timing problem.

The beacon detector had a different failure mode. A fixed threshold of 300 ADC counts rejected a sweep that peaked at 92. We changed the search to use the peak from the current sweep.

<p align="center">
  <img src="media/beacon-top.jpg" width="47%" alt="Component side of the infrared receiver">
  <img src="media/beacon-bottom.jpg" width="47%" alt="Solder side of the infrared receiver">
</p>

*The two sides of the infrared detector board. The analog front end filters and amplifies the signal before the PIC32 samples it.*

## Verifying a shot

The software samples the ball sensor every 5 ms. After staging, the flywheel spins up for one second and then coasts as the stepper feeds the ball. Three clear samples confirm passage through the feeder. A field video is needed to check where the ball landed.

This is a team project. The control notes refer to the report for firmware revision `62f5a82`. The complete build and course framework are excluded from this review copy.
