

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



## Motor control section

Currently, 1/4 steps, 1/256 interpolation, and stealshop configuration for the stepper drivers seams to be a good compromise. The only problem is that CFG2 pin needs to be floating (open) for that configuration according to the following table : 

| CFG2 | CFG1 | Steps | Interpolation |     Mode    |
|:----:|:----:|:-----:|:-------------:|:-----------:|
|  GND |  GND |   1   |       -       | spreadCycle |
|  GND |  VIO |  1/2  |       -       | spreadCycle |
|  GND | OPEN |  1/2  |     1/256     | spreadCycle |
|  VIO |  GND |  1/4  |       -       | spreadCycle |
|  VIO | OPEN |  1/4  |     1/256     | spreadCycle |
| OPEN |  VIO |  1/4  |     1/256     | stealthChop |
|  VIO |  VIO |  1/16 |       -       | spreadCycle |
| OPEN |  GND |  1/16 |     1/256     | spreadCycle |
| OPEN | OPEN |  1/16 |     1/256     | stealthChop |


A simple test was performed to validate that all the functions were working.
```c++
#include <stdio.h>

#define PIN_ENABLE 2
#define PIN_CFG0 19
#define PIN_CFG1 16
#define PIN_CFG2 17
#define PIN_CFG3 18

/* stepper 1*/
#define PIN_STEP_4 15
#define PIN_DIR_4 14

int main(){

}
```


## The bodges

Multiple bodges, or fixes, needed to be done in order for the PCB to work as expected.

### Power Module

An incorrect footprint used during design for the 5V uninterupted power rail needed fixing : The ground and trim pins were reversed. In order to solve the mistake, the trim pin was cut on the power module, kapton tape was used to isolate the remaining pin, and the module was soldered back. A wire was used to connect the GND pin of the module to a nearby ground connection on the PCB.

**INSERT PHOTO OF THE BODGE WIRE**

### Stepper driver power sequence

A specific power sequence was needed for the TMC2100 drivers used : 
according to some documentation, the VIO pin had to always be powered after the VM pin. Otherwise, a large current could be fed frm VIO to the motor, damaging the VIO power supply.

The fix that was conceived was : 
- to cut the VIO trace coming from the propulsion raspberry pi pico
- solder A 3.3V linear regulator (The **INSERT REGULATOR** was used) that is powered by VM directly.

As a result, VIO could only be high when VM was also high.
Here is a photo of the bodge : 

**INSERT PHOTO OF THE UPCOMING FIX**

### Wrong footprints for the connectors : 

Self explanatory, the footprints of all the PH connectors were no the ones we are used to using. We usually use the XXX but the footprints were the XXX.
