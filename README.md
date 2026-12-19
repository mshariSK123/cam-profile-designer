# Time-Based Cam Profile Designer

Design cams based on motion timing requirements.

**Developed by:** Meshari Alkinaidri  
**Department:** Mechanical Engineering  
**University:** King Abdulaziz University (KAU)  
**Version:** 3.0  
**Year:** 2026  

## What it does

The user enters four motion times in seconds and the cam dimensions. The program calculates the cycle time, speed and phase angles, then the cam profile and its coordinates.

Motion Time Requirements → Engineering Calculations → Cam Profile → Manufacturing Coordinates

## How the workflow differs

- **Angle-based:** angular intervals + rotational speed → motion timing and cam geometry.
- **Time-based (this program):** motion durations + geometrical parameters → rotational speed, angular intervals and cam geometry.

The program uses standard cam theory. Time-based design is a practical way of working, not a new engineering principle.

## Files

- `index.html`: the complete program in one file
- `Time-Based_Cam_Profile_Designer_User_Manual.pdf`: user manual
- `Validation_Report.pdf`: tests and results
- `CHANGELOG.md`: changes in each version

## Publish on Netlify

Drop the ZIP file on your site's page in Netlify, or upload the five files to a public GitHub repository and turn on GitHub Pages (Settings > Pages > Branch main). Keep the file names: the manual button uses the PDF name. There is no build step and no server code.

## Assumptions

Constant angular velocity, one motion cycle per revolution, radial disc cam, translating (in-line or offset) or oscillating follower with a knife-edge, roller, flat or spherical face, and rigid-body kinematics. The program does not check stress, dynamic forces, fatigue or motor torque.

Typeface: Barlow, SIL Open Font License 1.1.
