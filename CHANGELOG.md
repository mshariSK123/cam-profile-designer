# Changelog

Developer: Meshari Alkinaidri

## 3.0 (December 2026)

**Added**
- Free list of motion segments (up to 24): any number of rises, falls and dwells, each with its own time, height and motion law
- By time (default) or By angle with the cam speed in RPM or rad/s; switching converts the values
- The peak velocity, acceleration, jerk and pressure angle show the cam angle where they occur (every place, when a law peaks more than once)
- Offset of a translating follower
- Four contact shapes: knife-edge, roller, flat-faced and spherical-faced; flat faces also on an oscillating arm
- Checks for flat faces: cusps, face width or face length
- Name in the title: Time-Based Cam Profile Designer (Eng: Meshari Alkinaidri)

**Fixed**
- On a fall, the two one-sided values at a jump inside Constant Acceleration and Trapezoidal laws were drawn in swapped order

Inputs saved by versions 1 to 2.1 still load. Their designs give the same coordinates as before.

## 2.1 (December 2026)

**Added**
- All nine motion laws of Norton's Table 9-5: Constant Velocity, Constant Acceleration, Simple Harmonic, Cycloidal, Trapezoidal, Modified Trapezoidal, 3-4-5 Polynomial, 4-5-6-7 Polynomial and Modified Sine
- Oscillating (swinging arm) follower: swing angle, arm length and pivot distance, with results in degrees and rad/s
- Velocity jumps (constant velocity) shown as infinite acceleration, with a design warning
- Manual section on the oscillating follower and a table of all nine laws

**Changed**
- Footer and documents show version 2.1

All V2.0 designs give the same coordinates as before.

## 2.0 (December 2026)

**Added**
- New name, subtitle and time-first input order
- Cam rotation selector, clockwise or counterclockwise, applied to the profile, animation and exported files
- Jerk diagram, peak jerk and live jerk reading
- Time axis by default, with a switch to cam angle
- One colour per motion phase in all diagrams, the drawing and the table
- Marks for acceleration jumps and undefined jerk at phase boundaries
- Cycle time, angular velocity and peak velocity among the main results
- Comparison of time-based and angle-based workflows
- Developer information, README and validation report

**Changed**
- Pressure angle diagram moved to its own section
- Generate and Reset stay visible on small laptop screens
- Manual rewritten, with a new file name and a download button

**Fixed**
- Very large acceleration and jerk values no longer overflow their space
- Phase labels no longer touch the ring in the cam drawing

Counterclockwise coordinates are identical to version 1.

## 1.0 (December 2026)

First release.
