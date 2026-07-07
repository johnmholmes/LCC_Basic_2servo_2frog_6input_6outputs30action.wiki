## Making The Node Yours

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


#### Please note 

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

During normal operations when the node is powered up the servo will go to the 90 degree and then slowly move to the "Closed / Position 1" position. The term "Closed" and "Thrown" have been adopted as these are what are used within JMRI.

#### Servo Pin Selection

To allow you to control the 2 servos which must be connected to the correct data pins on the ESP32.

- Servo 1 is attached to pin D32, The tab will be highlighted at first wen you open the node.
- Servo 2 is attached to pin D33, To change to that servo you need to click on the tab to swap over to configuring that servo.

You can see the two tabs highlighted here in "Yellow" and "Green" just for clarity.

<img width="566" height="142" alt="servo pins" src="https://github.com/user-attachments/assets/a4c7cd90-6dc5-4d9c-a675-014d2810fa33" />

- The description box allows for 23 characters to be used for Serov location to be stored.
