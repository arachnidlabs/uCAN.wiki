# Overview

As described in the [data link layer](Data link layer) specification, uCAN defines a number of network layer protocols. These protocols are divided into broadcast and unicast. Within this division, each protocol has a unique protocol identifier, and specifies a format for the protocol data subfield - 6 bits for unicast protocols, and 14 bits for broadcast protocols.

# Unicast protocols
## 0 - YARP - Network management
This is the network management and address assignment protocol. All nodes must implement this protocol; all other protocols are optional.

Message ID subfield:

    +-+-+-+-+-+-+-+-+
    |Q|R|H|Reserved |
    +-+-+-+-+-+-+-+-+

Q: Query
R: Response
H: Contains Hardware ID

Body:

    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |Node ID        | Hardware Address                                                                              |
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
 
### Q=1 R=0: "Address Query".
 
When a node sees a query message with its recipient ID and a zero hardware address, or with a broadcast recipient ID and its hardware ID in the body, it MUST respond with a query response. The H bit is set iff the message contains a hardware ID.
 
### Q=1 R=1 H=1: "Address query response"
 
This is similar to the message above, but with both the hardware address and node address filled in.  A node SHOULD send an address query response when it acquires a new address.
 
### Q=0 R=1 H=1: "Address Assignment"
 
This is similar to the address query response, except that it assigns a nodeid to a hardwareid.  This can be used to provide static addresses.

### Q=0 R=0: invalid.

Implementations should ignore these messages.

### Address assignment procedure 
Step 1: Implementations are encouraged, on startup to send an "Address Query" with their hardware address, and a broadcast recipient ID.  If they get an "Address Assignment" reply, they should use that address and goto step 4.
 
Step 2: If they don't get a response after at least 1000ms, then they should send a query for the last 7 bits of their hardware address.  If there is no reply after at least 1000ms, they should use that address and goto step 4.
 
Step 3: If they do get a reply, then they should increment their address by one modulo 0x7F, and send a query.  If there is no reply after at least 1000ms, they should use that node address and goto step 4, else they should goto step 3.
 
Step 4: They should assign themselves this address, and send a "Address query response" packet, "claiming" that address.
 
A nodeid can have multiple hardware addresses.  Only one hardware address is necessary for each node.
If a node wants to statically assign an address, it SHOULD set the 7th bit of the nodeid.

## xx - uCAN UDP - Datagrams

This protocol allows nodes to send each other arbitrary datagrams, with the format determined by the receiving application. The entire 6 bit protocol data subfield is specified as a destination port number, to allow multiple different datagram services to be distinguished.

There is no centralised allocation of uCAN UDP port numbers; it is up to applications to agree on these, and on datagram formats, themselves.

# Broadcast protocols

## xx - Event

This protocol allows nodes to broadcast event notifications and information. Messages can be sent either as a result of an event occurring, or on a regular basis to update the network as to the current status of a subsystem.

The protocol data field is divided up as follows:

 * Event type (7 bits)
 * Event subtype (7 bits)

The event type field specifies the general type of the event, and defines the format of the body of the message. Examples include measurement, analog value, digital value, or alarm. All events of a given event type share a common data format.

The event subtype field specifies the specific type of the event. For instance, an event with event type 'measurement' may have subtypes including 'weight', 'length', and 'voltage'.

Many event types specify a 'zone' and a 'subzone' in the body of the message. Zones and subzones are user-allocated, and allow events to be divided up to make it easier for other devices to filter and act on event notifications. **TBD: Should all event types have zone/subzone?**