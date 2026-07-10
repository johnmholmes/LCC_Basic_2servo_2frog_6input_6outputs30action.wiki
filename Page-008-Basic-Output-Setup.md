## ## Making The Node Yours For Output Setup

The basic output setup screen looks very busy at first. Hence why I am showing this at the top. The reason this looks more complicated than the inputs, is because we use a term called "Actions". In this node we have 30 possible actions, that cover the 6 output pins.

<img width="900" height="500" alt="Screenshot 2026-07-08 100319" src="https://github.com/user-attachments/assets/38deee13-8995-4d33-a88e-7aedb33c950a" />

#### What Is An Action

Basic overview of what is an "Action" allows for each pin to be changed from the following states. In the early 2 servo 8 IO sketch you could only teach one state for the output pins so on or off with flashing. Which I felt was to limiting for my layout.

- None / Inactive, This really means you have not decided to setup this pin yet.
- Drive LOW, This is handy if you need to turn off the LED. After using it in another state.
- Drive HIGH, This is for having the LED state on until it receives another event to change its state.
- Asynchronous Flashing, You can control the speed of the flashing with the sliders. Explained in more details later on in the document.
- Double Strobe Flashing, Is another type of flashing.
- Random Flicker, Might be handy for turning of lights inside or outside of a building.

### Action Group Tabs

The 30 actions have been split into 3 groups of 10 actions as can be seen below.

<img width="900" height="112" alt="action 1" src="https://github.com/user-attachments/assets/0eb933a1-9122-4407-a6fb-3c94ce868eff" />

- Ensure you click on the right tab when teaching the events as you add more actions to the various output pins.

### Individual Action Tab

Once you have clicked on a Action group you will be presented with 10 Action tabs. Choose the Action number you  wish to edit.

- Each Action group use the same numbering system, so 1 to 10 this was done to reduce the code base.

<img width="900" height="232" alt="action 2" src="https://github.com/user-attachments/assets/704537e6-7854-4550-9a7f-2e1583c71ca7" />

- Each Action has its own description box of 23 characters you can use.
- Each Action also has a consumed activation Event ID which we use to teach the output pin to react to. More details will be discussed in the Teaching Events section. 
- Note we only have one event available. This allows for us to have more than one Action for a dedicated pin.

### Target Hardware Logic Pin

We use the drop down list to setup which pin we are going to use for a particular Action. There are 5 possible effect, but you could have  different flash rates if you wish. Some pins you may only want two effects like HIGH and LOW.

<img width="900" height="281" alt="action 3" src="https://github.com/user-attachments/assets/3679b905-b4bb-4412-a8ac-ec21d1172b60" />

- Default on first install is None / Inactive
- D22 On the righthand side of the shield
- D23 On the righthand side of the shield
- D13 On the lefthand side of the shield
- D12 On the lefthand side of the shield
- D14 On the lefthand side of the shield
- D27 On the lefthand side of the shield

- Once you selecta pin you will need to click on the "Write " button or "Save Changes" at the bottom of the page.

### Output Lighting Effect Type

This is how you select the type of effect. it has 6 choices to choose from.

<img width="900" height="212" alt="action 4" src="https://github.com/user-attachments/assets/27db189c-e864-4820-bd24-1ec4aa2ad90b" />

- Default on first install None / (Idle Output)
- Drive LOW (Ground Pin)
- Drive HIGH (Supply 3.3 volts)
- Asynchronous Flashing (You need to set the two delay time sliders) See next section.
- Double Strobe Flash Effect (You need to set the two delay time sliders) See next section.
- Random Flicker Emulation (You need to set the two delay time sliders) See next section.

### Delay Parameters

This last section is used to get the different effects to work as you want them. You can choose a value between 0 and 255. Which offers a lot scope for different effects you may wish for your layout. Experimentation with different time values to see what happens.

<img width="900" height="270" alt="action 5" src="https://github.com/user-attachments/assets/4e1338bd-73e4-4f8b-abb5-be46c0919139" />

#### LOW and HIGH 

The sliders do not have any effect in this mode as they are for turning on and off an LED.

#### Asynchronous Flashing

For this effect to work we have to change both values for this to work. You can set them with values if you wish to alter the flash rates.

- both values set to 1 will cause the LED to flash approximately ever 100 milliseconds.
- Both values set to 100 would cause the LED to flash approximately every 10 seconds.
- The maximin time is about 25.5 seconds.
- Setting the value differently will effect the On or Off Times for the LED. 
- To stop the flashing effect you will need to have a Action that sets the pin to LOW.

#### Double Strobe Flash Effect

This is nice for road works LEDs this also requires both values to be set for both On and Off timing.

- I would suggest something like Parameter 1 set to 1 and Parameter 2 set to 5. This will flash the LED two times quickly and then have an off period of about 500 milliseconds.
- You can try different values to achieve the effect you want.

#### Random Flicker Emulation

This is to allow for random turning on lights either in or outside a building. Again both values need to be set.

- You will need to experiment with the values I would suggest starting with small values to get a feel for the length of time you require.
- The higher value is not linier so extends the effect times more.



