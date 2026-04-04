# deft_pro_binding

This program handles button binding on the Elecom Deft Pro trackball mouse to utilize its maximum potential on Ubuntu.
This program acts as an alternative to Elecom Mouse Assistant in Ubuntu.


## Buttons

The button numbering follows the default numbering used on Elecom Mouse Assistant.

![alt text](docs/images/deft_pro_button.png)

Based on `xinput query-state` result, there are 2 classes : 
- ButtonClass 
- ValuatorClass 

### ButtonClass

| xinput | Button Name | Button Number | Default Function |
| :--- | :--- | :--- | :--- |
| button[1] | L | 1 | Left click |
| button[2] | Scroll middle button | 3 | Middle button |
| button[3] | R | 2 | Right click |
| button[4] | Scroll up | ^ | Scroll Up |
| button[5] | Scroll down | v | Scroll Down |
| button[6] | Scroll Tilt left | < | Scroll left |
| button[7] | Scroll Tilt right | > | Scroll right |
| button[8] | ▶ | 4 | Back |
| button[9] | ◀ | 5 | Forward |
| button[10] | Fn1 | 6 | |
| button[11] | Fn2 | 7 | |
| button[12] | Fn3 | 8 | |

### ValuatorClass 

Mode=Relative Proximity=In 

| xinput | Default function |
| :--- | :--- |
| valuator[0] | X position |
| valuator[1] | Y position |
| valuator[2] | Value for scroll left/right |
| valuator[3] | Value for scroll up/down |


## Appendix

### Useful commands

1. Get list of input 
    ```
    xinput list 
    ```

2. Get the ID of each button
    ```
    xinput query-state <ID> 
    ```

    or using GUI,
    ```
    xev
    ```


### References

1. Key binding method (in Japanese)<br>
    https://intaa.net/archives/15797
