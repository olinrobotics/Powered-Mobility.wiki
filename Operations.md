
# Chair Operations

This document outlines some of the basic chair operations, including bringup/shutdown of the system, charging, etc.

## Hardware

1. Turn on the fuse.
2. Turn on the system switch for components.
3. Turn on the chair and make sure battery level is sufficient.
4. Turn on the NUC.
5. Verify that all ports on the USB hub are lit up.
6. Wait until the NUC boots up (check the connected screen)
    
## Software

1. Make sure your ground station laptop is connected to OLIN-ROBOTICS.
2. ssh into the NUC and the Raspberry Pi.
    1. (NUC) `ssh lair@192.168.16.61`
    2. (Pi) `ssh jamiecho@192.168.16.72`
3. Setup remote ROS connections:
    1. (NUC) `ros_setup 192.168.16.61`
    2. (Pi) `ros_setup 192.168.16.72 192.168.16`


# Shutdown

