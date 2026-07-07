## Basic Input Setup

The node firmware give you control over 6 inputs. These are all located on the righthand side of the sensor shield.

<img width="500" height="143" alt="input 1" src="https://github.com/user-attachments/assets/73777b09-f3d0-4f61-b951-64cf4822a2a0" />

### Pin Allocations

You need to click on the tab to setup each input pin.

- D16
- D17
- D5
- D18
- D19
- D21

You can also give each pin a description up to 23 characters.

### Input Operation Mode

The firmware supports two different modes that can be used for various types.

<img width="600" height="170" alt="input 2" src="https://github.com/user-attachments/assets/bec78971-4994-4c9e-9d35-2bd486778338" />


-  Direct State Tracking (sensors or switches) This uses INPUT_PULLUP so the pins are held HIGH (3.3 volt State) by the ESP32 weak internal pull up resistors. This will send out the correct Event ID. Explained in the next stage.
-  Push Button Toggle State Change. This also uses the INPUT_PULLUP. So each press of the button, ground the pin to 0 volts. The logic state will send out the relevant Event. 
