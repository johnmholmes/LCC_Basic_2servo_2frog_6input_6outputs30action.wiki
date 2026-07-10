## Making The Node Yours For Servos

So after installing the firmware on to the ESP32 it comes with certain sections already filled in. 

### Node Name & Description Section

The first section is the Node Name & the Node description.

<img width="600" height="200" alt="node details" src="https://github.com/user-attachments/assets/6fc6ea4d-b96e-4876-9bd1-bce194c63eb3" />

- The Node name can be changed to anything up to 19 characters in length.
- The Description can be up to 23 characters in length.
- Once you are happy with your choices you can click on the two "Write" buttons, or click on the "Save Changes" button at the bottom of the screen.
- You can always come back and changes this in the future if you wish.

### Turnout Servo Speed Configuration

You only have the capability of setting one speed for both servos. This saves in adding more complexities to the firmware.

<img width="700" height="167" alt="servo speed" src="https://github.com/user-attachments/assets/18d89c7a-8d32-458b-b6e4-102eb35706ab" />


### Please note 

You must power the servos from a separate 5 volt power supply. Failure to do this is likely to cause the ESP32 to reboot due to the current draw made by the servos. Also at 3.3 volts you are likely to see noise pick up from other electrical items on your layout. 

- The node comes with its value set at 20 which gives a nice sweep speed.
- Going down to 5 offers the slowest movement for the servo.
- Going to 50 will move the servo at the fast speed.
- These setting we have found work the best.
- If you move the slider the new value will automatically be saved to the ESP32 hardware.
- If you type into the small box instead you will need to click on the "Write" button for the new value to be saved. The slider will then move to the new value.
- If you type a value above the maximum value, it will drop down to the value of 50.

### Initial Servo Setup

The firmware will start the servos at the 90 degree position. This is to allow the end user to set the servo horn correctly to suit their layout needs. If the servo is not in the 90 degree position from the factory. The servo will move very quickly to the 90 degree position. The slider only takes effect. Once the two end stop positions have been set.

During normal operations when the node is powered up the servo will go 90 degree and then move to the "Closed / Position 1" position slowly. The term "Closed" and "Thrown" have been adopted as these are what are used within JMRI.

Also during normal operation the servos will be detached after moving to either of the set end points after 4 second. If you are calibrating the servo positions, the servo will stay attached until you trigger the servo to move between the two positions. Then it will detach again.

#### Servo Pin Selection

To allow you to control the 2 servos which must be connected to the correct data pins on the ESP32.

- Servo 1 is attached to pin D32, The tab will be highlighted at first wen you open the node.
- Servo 2 is attached to pin D33, To change to that servo you need to click on the tab to swap over to configuring that servo.

You can see the two tabs highlighted here in "Yellow" and "Green" just for clarity.

<img width="566" height="142" alt="servo pins" src="https://github.com/user-attachments/assets/a4c7cd90-6dc5-4d9c-a675-014d2810fa33" />

- The description box allows for 23 characters to be used for Serov location to be stored.

#### Servo Fine Control

The node allows for 3 position to be set per servo. As you can see by the next 3  pictures. The three heading for "Closed Midpoint And Thrown" on a Mac look strange as they appear in the middle of the screen. My suggestion is to use the following terms for each position.

- Position 1 or Closed.

<img width="600" height="200" alt="closed" src="https://github.com/user-attachments/assets/b76b238f-a66f-4f91-b217-d91716cc2973" />

- Your node will start up with the Position 1 tab highlighted as can be seen above.
- The next thing you will notice is the Event ID for the Position 1. I will go into more details once we get into teaching events to make things happen on the layout.
- The next thing is the slider for altering the servo position 1 end stop. Depending on how you have mounted the servo it may require you to go in either a anti-clockwise direction. In which case the slider will be moved to the left. making the angle setting a lower value. If you need to go in a clockwise direction. You mover the slider to the right. Resulting in a higher number.
- Due to the delicate nature of smaller turnouts I would recommend you start of with very small adjustments. This is best done by using the small text box, rather than the slider. Often turnouts only need a small amount of movement to go from Closed to thrown. Depending on the hole used on the servo horn you can change the range of movement.
- You can use your arrow keys also to move the slider if you wish. Just take care, as you could risk damage to your turnout.
- Moving the sider will start the servo moving straight away. However the text box requires the value to be typed in and the the "Write" button to be clicked. The servo will then move to the new saved angle.


- Position 2 Midpoint 

This you can change if you wish too. This maybe handy for animations.

<img width="600" height="200" alt="Midpoint" src="https://github.com/user-attachments/assets/85b4a159-2700-45dc-b3b4-f05e3d7b3074" />

- If you want to change it angle moving the slider or typing into the text box will not cause the servo to move automatically. To get the servo to move we need to use the button marked "More" and select the "Trigger" as seen below. This will then move the servo for you.

<img width="600" height="250" alt="more" src="https://github.com/user-attachments/assets/d4e7f7b6-525a-4f80-878e-e3e0a5f91e12" />

- Position 3 Thrown

The same goes for Position 3 as for position 2 The servo will only move once you have change the angle slightly and used the "More and Trigger" command.

<img width="600" height="200" alt="Thrown" src="https://github.com/user-attachments/assets/a5035762-8868-4bf3-be85-a329e44387ec" />

- Once you have triggered it once you can then adjust the end stop position that suites you turnouts needs.

#### Servo Extra Events

This section we see 4 extra events that are used for different things on the layout.

<img width="600" height="200" alt="4 events" src="https://github.com/user-attachments/assets/8fdd596d-a739-4a44-9cf8-fcdb32f10103" />

- The top event gets sent out when the servo reaches the Position 1 Closed angle. This can be used for getting an LED to light once the turnout is in the closed position.
- The second on does the same when the turnout reaches the thrown position. Again handy if you want an LED to light once the turnout is in the thrown position.
- The third is sent when the servo passes through the midpoint region towards the thrown position. Now you do not need to use this event for the Frog relay. As this is is controlled within the firmware. It uses D25 for servo 1 and D26 for servo 2. The pin will be in its HIGH State when in the Thrown position. So you need to wire the relay accordingly.
- The final one is sent out when the servo is travelling in the opposite direction toward closed. The pin will be in its LOW State when in the Closed position. So you need to wire the relay accordingly.


