## Making The Node Yours For Input Setup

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


-  Direct State Tracking (sensors or switch) This uses INPUT_PULLUP so the pins are held HIGH (3.3 volt State) by the ESP32 weak internal pull up resistors. This will send out the correct Event ID. Explained in the next stage.
-  Push Button Toggle State Change. This also uses the INPUT_PULLUP. So each press of the button, ground the pin to 0 volts. The logic state will send out the relevant Event. 

### Input Delay Settings

The inputs can send out its two associated events either instantly the input is changed or delayed from 0 to 25.5 seconds. This is useful depending on what you are going to have another output doing.

<img width="600" height="200" alt="input delays" src="https://github.com/user-attachments/assets/9fb55a8b-07b2-45d9-83e1-af95b8e5552f" />

- The top slider is used when the sensor goes to its LOW (0 volt) state. 0 equals instant and 255 equals 25.5 seconds. Due to the multiplying factor of 100ms.
- The bottom slider is used for the opposite state change.

### Event ID's

We have two events that allow us to control other devices, either on this node or other nodes on the Can bus network.

<img width="600" height="182" alt="input ids" src="https://github.com/user-attachments/assets/24caabd0-6be3-40d2-acf0-f4df998ab348" />

- The top one is used for when you press the button, or set your switch to go to 0 volts, or you sensor takes the ESP32 pin to 0 volts.
- The lower one is for the opposite stage change. 
- Note some infrared sensor go HIGH state when the have an object placed in front of them. So the logic would need to be reversed when teaching these events to other items.



