## Basic Output Setup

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

#### Action Group Tabs

The 30 actions have been split into 3 groups of 10 actions as can be seen below.

<img width="900" height="112" alt="action 1" src="https://github.com/user-attachments/assets/0eb933a1-9122-4407-a6fb-3c94ce868eff" />

- Ensure you click on the right tab when teaching the events as you add more actions to the various output pins.
