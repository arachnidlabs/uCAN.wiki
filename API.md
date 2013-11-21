# Overview
This document describes a recommended structure for the uCAN API. Implementations should adhere to this API as closely as possible, while making allowances for the requirements and idioms of the target language and platform.

# Low Level API
These APIs form the low level API, intended to provide a simple abstraction layer on which to build implementations of the uCAN network layer protocols. This section is provided as an example of a minimal low-level API that higher level protocols can easily build on.

## MessageId object
The MessageId is a struct with the following format:

    priority unsigned int : 2;
    protocol_id unsigned int : 4;
    broadcast unsigned int : 1;
    subfields unsigned int : 14;
    sender unsigned int : 8

Optionally, the MessageId may be represented as a union of broadcast and unicast ID structures.

## HardwareID object
The HardwareId is a struct encapsulating the 6 bytes of a hardware ID:

    address unsigned byte[6];

## Bus object
The Bus object encapsulates all access to the CAN bus.

### Bus(HardwareId hardware_id, unsigned int node_id)
Constructs a Bus object given a 48-bit hardware ID and 8-bit node ID. Platform-specific parameters (bus identifier, etc) may additionally be required.

### void send(MessageId id, byte[] message)
Transmits a uCAN message on the bus.

### void register_handler(int broadcast, int protocol, function handler)
Registers a handler function, which will be called whenever a message for the specified protocol is received.

The handler function should have the signature:

    void handler(MessageId id, byte[] message)

### void receive()
Checks for and processes any incoming messages. This function should be called regularly to ensure messages are handled in a timely fashion. Platforms that provide a means to automatically handle incoming messages - such as with callbacks from the underlying bus - may omit this function.

receive() should return a boolean indicating if any messages were processed.

# High Level API
The high level API implements functions typically called directly by user code, which in turn rely on lower-level functions.

High level API functions may be implemented on the Bus object (where it exists), or on separate protocol classes that are passed a Bus object in their constructors.

## YARP protocol
All APIs must support the YARP protocol.

Address query messages must be handled internally and automatically, by generating an appropriate query response. Likewise, address assignment messages must be handled automatically by changing the node address immediately.

### void ping(unsigned int node_id)
Sends a ping message to the specified node ID.

### void pingHardwareID(HardwareID hardware_id)
Sends a ping message to the specified hardware ID.

### void register_pong_handler(function handler)
Registers a function to be called when a ping response message is received. The handler function should be of the form `void handler(HardwareID hardware_id, unsigned int node_id)`. The new handler function replaces any previously registered function. Note that ping response messages may be received even in the absence of any prior ping message; this handler will be called for any ping response message seen on the entire uCAN network.

### void register_address_change_handler(function handler)
Registers a function to be called when this node's address changes. The handler function should be of the form `void handler(unsigned int new_node_id)`. The new handler function replaces any previously registered function.

### void set_node_address(HardwareId hardware_id, unsigned int node_id)
This optional function sends a message informing another node that it must change address to the provided address.
