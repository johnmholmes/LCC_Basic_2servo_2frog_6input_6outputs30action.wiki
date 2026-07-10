## JMRI CANUSB4 Connection

JMRI offers two way to open a LCC connection, Panel Pro, and LCC Pro. I will focus on Panel Pro in this document. 

### Step 1 Open Panel Pro.

- If this is your first time starting Panel Pro a web browser will open up explaining some details, you can close this down.
- In the Preference section
- Use the dropdown selector for the manufacture

<img width="700" height="300" alt="j1" src="https://github.com/user-attachments/assets/6a3440f6-ada3-47b3-8eac-91965de3127e" />

- Choose LCC from the list.
<img width="700" height="300" alt="j2" src="https://github.com/user-attachments/assets/64432966-ca1c-4c87-b4f7-fc350a606bc6" />

- Choose the System Connection dropdown.
<img width="700" height="300" alt="j3" src="https://github.com/user-attachments/assets/43ac0003-04d0-451b-a7f0-e55394bac364" />

- Select the bottom listing for the Can Via MERG CAN-RS or CAN-USB. 
<img width="700" height="300" alt="j4" src="https://github.com/user-attachments/assets/c11ba9b0-3c48-4036-88fc-f3ea7f251ba2" />

- Next select the serial port.
<img width="700" height="300" alt="j5" src="https://github.com/user-attachments/assets/c3c0298c-e202-4bee-ba35-89cfdd09595c" />

- You will see the port that you have your CANUSB4 plugged into.
<img width="700" height="300" alt="j6" src="https://github.com/user-attachments/assets/d037bedc-cbe5-4b56-aeda-79cd1ba881bf" />

- Finally click on the save button.
<img width="700" height="300" alt="j7" src="https://github.com/user-attachments/assets/f2a9282e-7b4d-405c-9820-8bc37f3dd808" />

- Click on restart and you will now see your LCC connection listed.
<img width="700" height="300" alt="j8" src="https://github.com/user-attachments/assets/1f03380d-bcf2-4982-8732-b89351ed314c" />

### Step 2 Opening the new node.

- Click the LCC on the tool bar at the top.
<img width="700" height="300" alt="j9" src="https://github.com/user-attachments/assets/3d89002c-b5ad-4c24-b92e-7bbf0834bfe2" />

- Select the configure nodes. and you will see the LCC Network Tree open showing any nodes you have connected on the can bus network.

<img width="700" height="300" alt="network tree" src="https://github.com/user-attachments/assets/7c89a52f-3b07-4661-85a8-fcda4e235987" />

- Click on the + symbol next to the node you have already uploaded to your ESP32.

<img width="700" height="300" alt="network tree 1" src="https://github.com/user-attachments/assets/1894e655-6c7c-4be3-ac86-1bab6024ba6e" />

- Finally click on the Open Configuration Dialog and a new window will open up.

<img width="700" height="300" alt="jmri 1" src="https://github.com/user-attachments/assets/a36f8e22-194d-4ca1-ad50-3efff9054018" />

- Clicking on the Segment Application configuration and the node configuration can be started.

<img width="700" height="300" alt="jmri 2" src="https://github.com/user-attachments/assets/e3b47700-2567-4056-86d9-20cbe8b9158e" />

On the next page I will talk about the Servo side of this sketch.
