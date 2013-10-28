# Overview

As described in the [data link layer](Data link layer) specification, uCAN defines a number of network layer protocols. These protocols are divided into broadcast and unicast. Within this division, each protocol has a unique protocol identifier, and specifies a format for the protocol data subfield - 6 bits for unicast protocols, and 14 bits for broadcast protocols.

# Unicast protocols
## 0 - YARP - Network management
This is the network management and address assignment protocol. All nodes must implement this protocol; all other protocols are optional.

Details TBD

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