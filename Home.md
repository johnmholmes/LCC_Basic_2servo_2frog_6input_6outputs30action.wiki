# Welcome to the LCC Basic 2 servo 2 frog 6 input 6 output 30 action 

After two years of exploring the CAN bus DIY side of LCC (Layout Command Control), with valuable guidance from Dr. David Harris, I transitioned from the Arduino Nano and MCP2515 modules to the **ESP32 DevKit 1** paired with the **SN65HVD230** transceiver modules. This move was made to take advantage of the ESP32’s significantly faster processing speed and much larger memory capacity compared to the Arduino Nano.

I initially documented the journey in a single GitHub repository. However, as the project grew, it became clear that each node would benefit from its own dedicated repository. This structure improves documentation, simplifies future maintenance, and makes it easier for users to work with individual designs. Earlier multi-MCU versions required testing every firmware build across multiple hardware platforms, which proved unsustainable.

The **Basic Series** is aimed at railway modellers who are comfortable using the Arduino IDE to upload pre-compiled firmware. Links to the relevant repositories are provided later in this document.

<img width="640" height="400" alt="IMG_4958" src="https://github.com/user-attachments/assets/65ee45e0-a9e4-4767-bee0-029c7fbcab27" />



#### Software Requirements & Installation

These nodes are based on the **OpenLCB Single Thread** library version **0.1.19**, available from the Arduino IDE Library Manager.

**Tested Environment**  
- Arduino IDE **2.3.10**  
- Espressif ESP32 Boards package **3.3.10**  
- Platforms: Windows 10/11, Linux Mint 20, and several macOS versions

**Installation Steps**

1. **Install Arduino IDE**  
   Download and install Arduino IDE version **2.3.10** from the official website:  
   [https://www.arduino.cc/en/software](https://www.arduino.cc/en/software)

2. **Install ESP32 Board Support**  
   - Open the Arduino IDE.  
   - Click the **Boards Manager** icon in the left sidebar.  
   - In the search bar at the top, type **“esp32”**.  
   - Find **“esp32 by Espressif Systems”** and install version **3.3.10**.  
   - Wait for the installation to complete.

3. **Install the OpenLCB Library**  
   - Click the **Library Manager** icon in the left sidebar.  
   - In the search bar, type **“OpenLCB Single Thread”**.  
   - Install version **0.1.19**.  
   - Click **Close** when finished.

4. **Verify Installation**  
   - Restart the Arduino IDE.  
   - Go to **Tools → Board → ESP32 Arduino** and select **ESP32 Dev Module** (or the specific variant you are using).  
   - Go to **Examples → Examples from Custom Libraries** and confirm that **OpenLCB Single Thread** appears in the list.

**Important:** Install the OpenLCB library **before** opening any of the example sketches from the repositories. If you skip this step you will see many compilation errors when trying to compile one of our sketches. We often find that people underestimate the importance of this step.

#### ESP32 DevKit 1 USB-to-UART Chip Notes

Most ESP32 DevKit 1 boards use one of two common USB-to-UART chips: the **CH340** (WCH) or the **CP2102** (Silicon Labs). The exact chip varies between manufacturers and board revisions. Some operating systems (especially Windows) may require the appropriate driver before the board is recognised for uploading firmware.

**Recommended Action**  
Identify which USB-to-UART chip is on your board using this helpful online tool:  
**[ESPConnect – Board Detector](https://thelastoutpostworkshop.github.io/ESPConnect/)**

**Official Driver Downloads**

- **CH340 Driver** (WCH – manufacturer)  
  [Download CH341SER (includes CH340) from WCH](https://www.wch-ic.com/downloads/CH341SER_ZIP.html)  
  *(Supports Windows 11/10/8/7, with one-click installer)*

- **CP2102 / CP210x Driver** (Silicon Labs – manufacturer)  
  [CP210x USB to UART Bridge VCP Drivers](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers)  
  *(Choose the Universal Windows Driver or the appropriate OS version)*

After installing the correct driver, connect your ESP32 DevKit 1 via USB and check that it appears in the Arduino IDE under **Tools → Port**.

**Tip:** On Windows, open Device Manager and look under “Ports (COM & LPT)” to see the assigned port and driver name.

### CAN Bus Interface on ESP32

The ESP32 features a built-in **CAN controller** (TWAI — Two-Wire Automotive Interface) that is fully compliant with the CAN 2.0B specification. However, it does not include a physical transceiver, so an external CAN transceiver is required to handle the differential signaling on the bus.

We use the **SN65HVD230** (or compatible modules such as SN65HVD230-based breakout boards) as the transceiver. This module operates at 3.3V and is well-suited for direct connection to the ESP32's GPIO pins.

#### Wiring Connections

For serial communication (UART), there is no official colour standard, but the industry generally builds on the I2C standard. Which does seem a bit confusing at times. 

Connect the transceiver module to the ESP32 as follows:

| ESP32 Pin     | SN65HVD230 Module | Description                          | Wiring Colour Suggestion |
|---------------|-------------------|--------------------------------------|--------------------------|
| **GPIO15** (D15) | **RX**            | CAN RX (data from bus to ESP32)     | White   |
| **GPIO2** (D2)   | **TX**            | CAN TX (data from ESP32 to bus)     | Green   |
| **3.3V**         | **VCC**           | Power supply for the transceiver    | Red     |
| **GND**          | **GND**           | Common ground                       | Black   |


- While I suggest the above colours for beginners to ensure they do not get things mixed up when starting out. You are free to use what ever colours you wish to use. The important part is to limit the cable length. I use 4 inch DuPont Female to Female ones. I also separate them to make it easier to form a nicer route when connecting them.
- Use a twisted pair of wires for the CAN_H and CAN_L lines to minimize noise being picked up from surrounding electrical items.
- **Important:** Ensure the module’s power selection jumper is set to **3.3V**, **not 5V**. Feeding 5V to the module will produce 5V logic levels on the RX/TX pins, which can **damage** the ESP32’s GPIO pins (which are **not 5V tolerant**) as well as the transceiver module.

#### Power Considerations

The shield / development board’s onboard 5V regulator is typically capable of supplying up to **~800 mA** total (this varies by board design and cooling). However, real-world limits are often lower due to heat dissipation.

The ESP32 module itself draws roughly 150–250 mA under normal operation, with peaks up to ~400 mA during WiFi/BLE transmissions.

Individual GPIO pins have much stricter limits:

- **Maximum source/sink current per GPIO**: 40 mA (absolute maximum rating)
- **Recommended continuous current per pin**: ≤ 20 mA

The SN65HVD230 transceiver draws relatively little current (~10–20 mA when active), so powering it directly from the ESP32’s 3.3V rail is generally safe. Monitor total current consumption if powering additional devices from the same rail to avoid brownouts or regulator overheating.

#### Additional Recommendations

- **CAN Bus Termination**: Place a **120 Ω** termination resistor between CAN_H and CAN_L at **both ends** of the bus. Many SN65HVD230 modules include a 120 Ω resistor soldered next to the Tx terminal — This needs to be removed if this node is not on the end of the bus.

<img width="400" height="200" alt="sn65hvd230" src="https://github.com/user-attachments/assets/18df1758-c607-4747-a36c-9a62b442533e" />

#### Checks before installing the firmware

- Ensure you have the 4 Dupont connectors the right way around.

#### Other Basic Nodes

There are other repositories for different applications on a layout.

- [2 Servo 8 I/O](https://github.com/johnmholmes/LCC_2servo8IO) The node that started my interest in LCC / OpenLCB. Limited input and outputs but still a powerful node. Hence its inclusion in the series.

- [16 input](https://github.com/johnmholmes/LCC_16_Input_Node) The the 16 inputs allow for various ways to get senor or switches to transmit events on to the Can bus for other nodes to respond to.

- [16 output](https://github.com/johnmholmes/LCC_16_Output_Node) This node allows for 40 actions to control the 16 output pins. So more than one effect can be used on each pin.

- [8 Output 40 Action 8 input](https://github.com/johnmholmes/LCC_8Output40Actions_8Input_Node) This node bring both the outputs and inputs into one node.

- [The route setter](https://github.com/johnmholmes/LCC_Route_Setter) This has 3 version inside of the repository. The 16 input version is ideal for a small mimic panel. To allow multiple turnouts to react to a single push button press. It staggers the events to reduce the load and servo power supply. The is also a version that does not use any inputs, but it take events from other nodes to trigger the different routes you wish to setup.



