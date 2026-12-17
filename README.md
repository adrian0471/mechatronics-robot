# Autonomous mechatronics robot

**UC Santa Cruz · ECE 118 · Team 10 · Fall 2026**  
PIC32 / Uno32 · Embedded C · Analog electronics · Event-driven control

Our team had ten weeks to build a robot that could find a stationary opponent, follow a boundary line and launch ping-pong balls through marked tower openings. I worked on the control firmware, analog signal conditioning and integration testing.

[Control firmware](firmware/) · [Photos and video](media/)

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

## Verifying a shot

The software samples the ball sensor every 5 ms. After staging, the flywheel spins up for one second and then coasts as the stepper feeds the ball. Three clear samples confirm passage through the feeder. A field video is needed to check where the ball landed.

This is a team project. The control notes refer to the report for firmware revision `62f5a82`. The complete build and course framework are excluded from this review copy.
