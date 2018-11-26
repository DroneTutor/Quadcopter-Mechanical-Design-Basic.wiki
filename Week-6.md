Mechanic work
1 Simplify the mechanical design for motor installation. 
Cancel the motor mount panel, and install the motor directly on the branch.

Issue: The motor axis could touch the mounting surface since it is sticking out. 
Fix: Apply gaskets between the motor and the branch to keep the motor axis away from the mounting surface.

Electronics work
1 Calibrate the electronics system.
Calibration of acceleration sensor, electronics compass, radio channels and flight mode.
Remote controller already associated the 2 handles with 4 radio channels. Manually set in remote controller to associate the SwC and radio channel 5 (Note, radio channel 5 should be physically connected on receiver)  
Once calibration is done successfully, the flight data interface on Mission Planner will show level status if leaving the flight controller on the flat desk.  

[calibration 1](https://github.com/DroneTutor/Quadcopter-Mechanical-Design-Basic/blob/master/drone20181126_1.mp4)

[calibration 2](https://github.com/DroneTutor/Quadcopter-Mechanical-Design-Basic/blob/master/drone20181126_2.mp4)

[calibration 3](https://github.com/DroneTutor/Quadcopter-Mechanical-Design-Basic/blob/master/drone20181126_4.mp4)

2 Electronics system test on desktop.
Set up the electronics system, and connect ESC&motor with the flight controller output. 
Keep the flight controller and GPS aligned (both arrows in same direction).
LED on fligt controller flashing in blue.
Press the button to unlock the system.
Press the throttle gear to right bottom for a while, and the system will beep for several seconds, which means the system is unlocked. On Mission planner, we could also watch the status transition from 'DISARM' to 'ARM'.
Operate the handles, we could see the motor turning. 
