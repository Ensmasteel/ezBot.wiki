

The main board (sometimes referred to as main_board_v2) of the 2023-2024 holonomic robot ezBot is a single Printed Circuit Board (PCB) that regroups both power and controllers. We can divide the explanation of the theory of operation of the PCB into 4 sections :
- The power
- The compute
- The motor control 
- The actuators control



## Power section

### Battery

The battery chemistry can either be lithium polymer (LiPo), lithium Iron Phosphate (LiFePo4), or lithium ion (Li ion). However the voltage needs to be between XX and 36 volts : the lower bound is given by the minimum voltage to produce the 7.4V and the upper bound is given by the maximum input voltage of the regulator for the uninterrupted regulator. Note that the motor voltage is equal to the battery voltage, this means that the performance of the motor (torque and speed) will directly be correlated with the battery voltage.

### Power rails

The power section of the main_board has a total of 4 power rails : 
- 1 uninterrupted (the emergency stop button doesn't cut this rail) 
    - **5V** at 6Amps, this rail is mainly for the raspberry pi SBC and the raspberry pi Picos. It is produced using a 2" by 1" stepdown brick made by Traco or Meanwell. 
- 3 rails protected by the emergency stop :
    - **+Vbat**, fused at XXamps and connected directly to the battery. This rail is for powering the steppers through the stepper-drivers.
    - **+5V** at YAmps, this rail is for the servos that use 5V. 
    - **+7.4V** at YAmps, this rail is for the servos that use this voltage.

## Compute section

Most of the compute on ezBot is done using a raspberry pi 4 or 5 single board computer. As theses two models of raspberry pi are pin compatible on their 40pin GPIO connector.

A single USB port is used to connect to the LIDAR using the LIDAR's serial to USB converter.

The LIDAR is the LD19 from LDRobot : by default it acquires the distance and intensity of 4500 points per second with a rotation rate of 10Hz. The microUSB cable is connected from the converter to the raspberry pi. The LIDAR is powered by the 5V rail of the raspberry pi.

![ld19WithConverter](./images/ld19WithConverter.jpg)
