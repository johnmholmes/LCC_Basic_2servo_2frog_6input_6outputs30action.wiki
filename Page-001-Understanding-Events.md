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

A consumer is a node that listens for specific events on the LCC bus and reacts when those events are received.

- Consumers are typically connected to output devices such as LEDs, servos, relays, sound modules, etc.
- Important: A node can also consume its own produced events. This powerful feature allows the node to react to its own inputs locally (for example, lighting local panel indicators, driving local signals, or triggering internal logic) without the events having to travel across the bus and back.

Key points about consumers:

- Each output can respond to one or more events.
- Outputs can react differently to “on” and “off” events.
- Common behaviours include simple HIGH / LOW, timed pulses, flashing, servo movement, or complex sequences.
- Multiple nodes (including the producing node itself) can consume the same event if taught to do so.

#### Configuring Events in JMRI

When setting up the node in JMRI, you can customize the default Event IDs to meet your layout’s specific needs.

The is done using the copy and paste technique:

- Have the producer node generate the desired event.
- Copy the Event ID shown in JMRI.
- Paste that Event ID into the consumer(s) you want to respond to it. Or the other way around in some cases.

This approach gives you full control over event routing and makes it easy to create complex behaviours such as signals, interlocking, or local feedback.