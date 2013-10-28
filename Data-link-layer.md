# Overview

uCAN defines its own protocol based on CAN extended frames. Only extended frames are valid in a uCAN network; standard frames are ignored. RTR frames are also not supported and are ignored.

# Addressing

Every node has a unique 8 bit address on a local network. Addresses can be assigned centrally, or autodiscovered on first connect by a node. This is governed by an ARP-type protocol, described as part of the [network layer](Network layer).

The address 255 is reserved as a broadcast identifier.

# Message ID

The 29 bit extended message ID is broken into fields:

* Priority (2 bits) 
* Protocol ID (2 bits) 
* Broadcast (1 bit)
* Subfields (14 bits) 
* Sender (8 bits)

## Priority

The priority of a message indicates how urgent or important it is; lower priority IDs denote more important messages, and win CAN bus arbitration. The four priority levels are:

 * 00: EMERGENCY: This message must be delivered, as soon as possible. Reserved for unusual and important events.
 * 01: URGENT: This message should be prioritised over normal traffic.
 * 10: NORMAL: This is the default priority.
 * 11: BULK: This message should be prioritised below normal traffic.

## Protocol ID, Broadcast, and Subfields

uCAN defines a number of different [network layer](Network layer) protocols. These are divided into unicast and broadcast protocols, a complete list of which are specified in the [network layer](Network layer) document.

A broadcast protocol is used entirely to send broadcast messages. One example of this is the event protocol, which sends event notifications to all listening nodes. Broadcast protocols have the broadcast bit set to 1, and may use the entire subfield field for protocol-specific data.

A unicast protocol can send either unicast or broadcast messages. Examples of this include the network management (YARP) and datagram protocols. Unicast protocols have the broadcast bit set to 0, and the subfield field is divided up as follows:

 * Protocol data (6 bits)
 * Recipient address (8 bits)

In the event that a unicast protocol message should be received by all nodes, the recipient address is set to 255.

The division of broadcast and unicast protocols in this manner makes it possible for a node with a typical mask-and-filter based CAN implementation to listen for all unicast messages specifically addressed to it regardless of protocol using only a single mask and filter.

## Sender

The sender field contains the sender's node ID. In the (unusual) event that sender does not have a node ID, this should be specified as 255; this should only be used when a node is attempting to acquire a node ID using the YARP protocol.