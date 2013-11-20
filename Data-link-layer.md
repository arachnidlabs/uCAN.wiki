# Overview

uCAN defines its own protocol based on CAN extended frames. Only extended frames are valid in a uCAN network; standard frames are ignored. RTR frames are also not supported and are ignored.

# Addressing

Every node has a unique 8 bit address on a local network. Addresses can be assigned centrally, or autodiscovered on first connect by a node. This is governed by an ARP-type protocol, described as part of the [network layer](Network layer).

 * Address 0 is reserved for the node in charge of YARP centralised address assignment, if one exists.
 * Addresses 1-127 are reserved for allocation by the YARP address assignment node.
 * Addresses 128-254 are 'self assignment' IDs; any node may assign itself an ID in this range.
 * Address 255 is the 'broadcast' address.

# Hardware Addresses

Each node also has a globally unique 48-bit hardware address. Much like ethernet MAC addresses, hardware addresses should be globally unique across all uCAN nodes everywhere.

Hardware addresses consist of a 24 bit Private Enterprise Number, followed by a 24 bit device ID. The Private Enterprise Number is assigned by IANA; PENs can be applied for [here](http://pen.iana.org/pen/PenApplication.page) free of charge. The device ID is assigned by the owner of the PEN; it is up to the owner of the PEN to ensure there are no duplicate node IDs.

    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    | PEN                                           | Device ID                                     |
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

The PEN 0xFFFFFF is reserved in uCAN as a testing ID; nodes may use this PEN for testing purposes on local networks, but no node should be shipped or provided externally using this PEN.

# Message ID

The 29 bit extended message ID is broken into fields:

    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |Pri| Proto |B|Subfields                  |Sender         |
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

* Pri: Priority (2 bits) 
* Prot: Protocol ID (4 bits) 
* B: Broadcast (1 bit)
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

Broadcast subfield:

    |-+-+-+-+-+-+-+-+-+-+-+-+-+-|
    | Protocol data             |
    |-+-+-+-+-+-+-+-+-+-+-+-+-+-|

A unicast protocol can send either unicast or broadcast messages. Examples of this include the network management (YARP) and datagram protocols. Unicast protocols have the broadcast bit set to 0, and the subfield field is divided up as follows:

    |-+-+-+-+-+-+-+-+-+-+-+-+-+-|
    | Protocol  | Rcpt Address  |
    |-+-+-+-+-+-+-+-+-+-+-+-+-+-|    

 * Protocol: Protocol data (6 bits)
 * Rcpt Address: Recipient address (8 bits)

In the event that a unicast protocol message should be received by all nodes, the recipient address is set to 255.

The division of broadcast and unicast protocols in this manner makes it possible for a node with a typical mask-and-filter based CAN implementation to listen for all unicast messages specifically addressed to it regardless of protocol using only a single mask and filter.

## Sender

The sender field contains the sender's node ID. In the (unusual) event that sender does not have a node ID, this should be specified as 255; this should only be used when a node is attempting to acquire a node ID using the YARP protocol.