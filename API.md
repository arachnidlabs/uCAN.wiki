# Overview
This document describes a recommended structure for the uCAN API. Implementations should adhere to this API as closely as possible, while making allowances for the requirements and idioms of the target language and platform.

# Low Level Protocol
These APIs form the low level protocol, intended to provide a simple abstraction layer on which to build implementations of the uCAN network layer protocols. Implementation of this interface is optional, but recommended

## MessageId object
The MessageId is a struct with the following format:

    priority unsigned int : 2;
    protocol_id unsigned int : 4;
    broadcast unsigned int : 1;
    subfields unsigned int : 14;
    sender unsigned int : 8

Optionally, the MessageId may be represented as a union of broadcast and unicast ID structures.

## Bus object
The Bus object encapsulates all access to the CAN bus.

### Bus(unsigned int hardware_id, unsigned int node_id)
Constructs a Bus object given a 48-bit hardware ID and 8-bit node ID. Platform-specific parameters (bus identifier, etc) may additionally be required.

### void send(MessageId id, byte[] message)
Transmits a uCAN message on the bus.

### void register_handler(MessageId mask, MessageId filter, function handler)
Registers a handler function, which will be called whenever a message matching the provided mask and filter is received.

The handler function should have the signature:

    void handler(MessageId id, byte[] message)

### void receive()
Checks for and processes any incoming messages. This function should be called regularly to ensure messages are handled in a timely fashion. Platforms that provide a means to automatically handle incoming messages - such as with callbacks from the underlying bus - may omit this function.
