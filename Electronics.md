This


Theory of operation of the main board (sometimes referred to as main_board_v2) of the 2023-2024 holonomic robot ezBot.


# Power section


The power section of the main_board has a total of 4 power rails : 
- 1 uninterupted (the emergency stop button doesn't cut this rail) 
    - **5V** at 6Amps, this rail is mainly for the raspberry pi SBC and the raspberry pi Picos. It is produced using a 2" by 1" stepdown brick made by Traco or Meanwell. 
- 3 rails protected by the emergency stop :
    - **+Vbat**, fused at XXamps and connected directly to the battery. This rail is for powering the steppers through the stepper-drivers.
    - **+5V** at YAmps, this rail is for the servos that use 5V. 
    - **+7.4V** at YAmps, this rail is for the servos that use this voltage.