## Step 1: Node ID

In the `config.h` tab, look at line 5. Use hex values as shown IE 0x NN

<img width="900" height="90" alt="Screenshot 2026-06-28 092744" src="https://github.com/user-attachments/assets/d5bed12a-9c22-4c44-b1ef-e62bf50dac2a" />

These nodes are set up for a **CAN bus** system, so each node must have a globally unique **Node ID** (6 bytes).

### How to Get Your Own Unique ID Range

1. Go to the [Request OpenLCB Unique ID Range](https://registry.openlcb.org/requestuniqueidrange) page.
2. Fill in your **First name**, **Last name**, and **Email address**.
3. Optionally add your **Organization**, a **URL**, and any **Comments**.
4. Click **Send request**.

> **Note**: Requests require moderator approval. Once approved, you will receive your allocated range (first 5 bytes fixed).  
> These values are in **hexadecimal**. In `config.h` you enter them as comma-separated values.  
> Example: `5,1,1,1,0x8E,0x03`

You can view all currently assigned ranges here: [View OpenLCB Unique ID Ranges](https://registry.openlcb.org/uniqueidranges).

After receiving your range, choose a value for the 6th byte (from `0x00` to `0xFF`) and update line 5 in `config.h` using the same comma-separated format.

## Step 2: Setup Factory Defaults

Line 9 in `config.h` is used to force a reset of the EEPROM to factory defaults.

```cpp
#define RESET_TO_FACTORY_DEFAULTS 1
```

Important steps:

- Ensure the value is set to 1.
- Compile and upload the sketch to your ESP32.
- Once the upload completes successfully, 
- change the value back to 0.
- Compile and upload the sketch again.

⚠️ This second upload is critical. Many people forget this step and then wonder why changes made in JMRI (or other configuration tools) do not persist after the node is power-cycled.