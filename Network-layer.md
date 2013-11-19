# Overview

As described in the [data link layer](Data link layer) specification, uCAN defines a number of network layer protocols. These protocols are divided into broadcast and unicast. Within this division, each protocol has a unique protocol identifier, and specifies a format for the protocol data subfield - 6 bits for unicast protocols, and 14 bits for broadcast protocols.

# Unicast protocols
## 0 - YARP - Network management
This is the network management and address assignment protocol. All nodes must implement this protocol; all other protocols are optional.

YARP divides up the 6 bit unicast protocol-data field as follows:

 * Query - 1 bit
 * Response - 1 bit
 * Reserved - 5 bits

YARP presently defines four messages, address query, address query response, address request, and address assignment.

### Address Query

An address query message has the Query bit set and all other bits unset. Two types of query message are supported: Hardware ID query and Node ID query.

A Hardware ID query has the recipient address field of the message set to 255 (broadcast), and a 48 bit hardware ID as the body of the message. If a node with a matching hardware ID exists on the network, it must respond with a matching address query response message.

A node ID query has the recipient address field of the message set to the target Node ID, and no message body. If a node with a matching node ID exists on the network, it must respond with a matching address query response message. A broadcast node ID query is also valid, with no payload and the recipient ID set to 255.

### Address query response

A query response message has both the query and response bits set to 1, and all reserved bits set to 0. A query response specifies the broadcast recipient ID (255) regardless of which node sent the query, and a hardware ID in the body of the message. When a node sees a query message with its recipient ID and no body, or with a broadcast recipient ID and its hardware ID in the body, it must respond with a query response.

Nodes may emit query response messages without a prior query message being received; all nodes must do this at least once when they first start up.

### Address Assignment Request

An address assignment request has the query bit, response bit, and all reserved bits unset. The recipient address is always the broadcast address (255). The body of the address assignment request message consists of the 6-byte hardware ID of the current node. The sender ID is set to the node's current node ID if it has one, and 255 otherwise.

Implementing address assignment requests is optional. An address assignment node may issue address assignment messages without first receiving a request, and the targeted node must honour those messages.

### Address Assignment
An address assignment message has the query bit unset, the response bit set, and all reserved bits unset. The recipient address of an address assignment message is the current node ID of the node if it is known, or the broadcast address if it does not have one. . The body of an address assignment message consists of:

 - Hardware ID (6 bytes)
 - Node ID (1 byte)

When a node receives an address assignment message containing its hardware ID and addressed to either its node ID or the broadcast address, it must immediately update its node ID to the provided ID.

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