## Understanding Events

LCC / OpenLCB is an event-driven protocol. Nodes communicate by producing and consuming events rather than constantly polling each other.
A single node can act as:

- A producer only,
- A consumer only,
- or both a producer and a consumer.

This firmware supports both roles.

### Producers

A producer is typically a node connected to input devices such as buttons, switches, occupancy sensors, or other physical inputs.
When the state of an input changes (e.g. a button is pressed or a sensor detects a train), the node produces one or more associated events on the LCC bus.
Key points about producers:

- Each input pin can be linked to one or more events.
- A single state change can trigger multiple events if configured that way.
- Events can be sent immediately or with a user-configurable delay (useful for debounce, timed sequences, or realistic signalling behaviour).
- Events are usually sent as a pair: an "active" (HIGH) event and an "inactive" (LOW) event, though this can vary by configuration.

### Consumers

A consumer is a node that listens for specific events on the LCC bus and reacts when it receives them.
Consumers are typically connected to output devices such as:

- LEDs (for signals, indicators, or panel lights)
- Servo motors or relays (for turnout control)
- Sound modules
- Other actuators

When a consumer receives an event it has been configured to listen for, it changes the state of its outputs accordingly.
Key points about consumers:

- Each output can respond to one or more events.
- A single output can react differently to an "on" event versus an "off" event.
- Consumers can be programmed with behaviours such as:
- Simple on/off control
- Timed pulses (e.g. momentary activation)
- Flashing or blinking patterns
- Servo positioning
- Complex sequences

Multiple consumers across the layout can respond to the same event simultaneously. This is one of the powerful features of the event-driven architecture.

