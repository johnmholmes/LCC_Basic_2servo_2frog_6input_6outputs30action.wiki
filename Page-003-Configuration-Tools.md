## Configuration Tools

You are now ready to configure your LCC-compatible node. A typical LCC (Layout Command Control) network will have at least two nodes on the CAN bus. To configure them you will need a suitable configuration tool.

This guide demonstrates the use of **JMRI** (Java Model Railroad Interface), a popular open-source option. Other configuration tools exist, but they are not covered in this document.

### Step 1: Install Java

JMRI requires **Java** to run. It is recommended to use **Java 21**.

1. Install Java 21 on your machine.
2. Detailed installation instructions can be found here:  
   [https://www.jmri.org/java/index.shtml](https://www.jmri.org/java/index.shtml)

> **Important:** Java must be installed **before** running the JMRI installer.

### Step 2: Download and Install JMRI

1. Download the latest **stable Production release** of JMRI for your operating system from the official site:  
   [https://www.jmri.org/download/index.shtml](https://www.jmri.org/download/index.shtml)

> **Tip:** Always use the stable Production release unless you have a specific reason to use a development/test build.

### Step 3: PC to CAN Bus Interface

To connect your computer to the LCC network, you will need a suitable **USB to CAN bus interface** (also called a LCC Gateway or LCC Adapter).

#### Commercial Options

- **SPROG LCC** – High-quality USB-LCC interfaces and other LCC modules.  
  Website: [https://sprog.us.com/](https://sprog.us.com/)  
  UK site: [https://www.sprog-dcc.co.uk/](https://www.sprog-dcc.co.uk/)

- **RR-CirKits** – Popular manufacturer of NMRA LCC compliant products.  
  Website: [https://www.rr-cirkits.com/](https://www.rr-cirkits.com/)

#### Step 4 DIY Option 

- **MERG CANUSB4**  
  A popular low-cost DIY kit from the Model Electronic Railway Group (MERG).  
  Website: [https://www.merg.org.uk/](https://www.merg.org.uk/) (kits available to members)

> **Important Note:** The MERG CANUSB4 kit **does not provide galvanic isolation**.  
> Cost-effective isolated CAN bus modules are readily available online and are strongly recommended to protect your computer’s USB/COM port from potential damage.

> **Tip:** After connecting any interface, ensure the CAN bus is properly powered and terminated. Always follow the manufacturer’s or kit instructions for correct wiring.

#### Building the MERG CANUSB4 (DIY Route)

This guide will use the **MERG CANUSB4** as the PC to CAN bus interface.

#### Requirements

1. Join the **Model Electronic Railway Group (MERG)**  
   Membership is required to purchase MERG kits.  
   → Join here: [https://www.merg.org.uk/](https://www.merg.org.uk/)

2. Purchase the **CANUSB4** kit from the MERG shop (available to members only).

#### Building the Kit

The CANUSB4 is an **all through-hole** kit, making it relatively beginner-friendly compared to kits with surface-mount components.

- The kit includes basic assembly instructions.
- It is **strongly recommended** to also follow the detailed step-by-step build guide created by MERG members. These guides include photos, useful testing tips.

You can find the latest build guides in the MERG kit locker page using the Blue ! icon. which open the kit details. Scroll down and download the latest build guide for this kit.

> **Safety Note:** The standard CANUSB4 does **not** include galvanic isolation. Consider adding a low-cost isolated CAN bus module between the CANUSB4 and your LCC network to protect your computer’s USB port.

Once assembled and tested, connect the CANUSB4 to your computer via USB and to your LCC CAN bus using appropriate wiring and termination.