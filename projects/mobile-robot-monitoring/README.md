# Mobile Robot Environmental Monitoring

**Status:** completed coursework, ECE 345 Linear Systems and Signals, Project 1. Rutgers University–New Brunswick, October 2026.

Modeled a robot route and air-quality sampling schedule through a 40 m × 20 m factory environment. This was a signal-modeling and planning project, not a physical robot build.

## Modeling work

- Planned travel from A = (2, 2) to B = (38, 18), accounting for circular and rectangular obstacles.
- Used a robot radius of 0.40 m and maximum speed of 1.0 m/s.
- Expressed x(t) and y(t) as sums of shifted ramps, and velocities as unit steps.
- Scheduled four 60-second sensing stops.
- Used a first-order SGAS707 response model with a 22-second time constant and approximately 50.66 seconds to reach 90% response.
- Reported a 296-second mission: 56 seconds of travel and 240 seconds of sensing.
- Produced trajectory, position, and speed plots in MATLAB.

## Engineering focus

Continuous-time signal modeling, trajectory planning, obstacle clearance, first-order sensor response, MATLAB visualization, and technical reporting.

## Available artifacts

Project writeup only. A recovered `Main_Project_1.m` only initializes the provided environment, and a separate sonar script belongs to a different task. Neither is presented as the completed route implementation.
