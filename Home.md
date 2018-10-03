# VER_LED:  taking over the on-board LED to blink version
(a state machine example)

## Description
This library blinks the on-board LED a specified number of times, then pauses, then repeats

## Implementation
State Machine with 4 states:

LED_INIT

LED_ON

LED_SHORT_OFF

LED_LONG_OFF


We also keep track of "which blink" we are doing.

## State Machine Diagram
![ver_led_state_machine](https://user-images.githubusercontent.com/43499190/46357760-c4ef3980-c622-11e8-947f-f7b6991b83d0.jpg)

## Timing Diagram Example (version = 3)

![ver_led_timeline](https://user-images.githubusercontent.com/43499190/46358954-62e40380-c625-11e8-8d40-61b8e86530bc.jpg)


![Screenshot](https://drive.google.com/file/d/1qolk3YEcC-HUnZh_H7Wg1X8570UNU5_V/view?usp=sharing)