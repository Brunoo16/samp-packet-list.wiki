# What is RPC?

Remote Procedure Call (RPC) is a protocol used to request a service from a client located in another computer on a network without having to understand the network's details.

Say you exploded a player, the server will be sending an RPC to the client requesting the explosion to be created.

The client also sends Remote Procedure Calls back. Say you entered a vehicle, your client will send an enter notification to the server, in that case, an RPC informing such event (RPC_EnterVehicle) will be sent.

# RPC Types

* Outcoming RPCs: RPCs sent by the server to the client.
* Incoming RPCs: RPCs sent by the client to the server.

# Priorities

* SYSTEM_PRIORITY: Internal Used by RakNet to send above-high priority messages.

* HIGH_PRIORITY: High priority messages are sent before medium priority messages.

* MEDIUM_PRIORITY: Medium priority messages are sent before low priority messages.

* LOW_PRIORITY: Low priority messages are only sent when no other messages are waiting.

# Reliabilities

* RELIABLE_SEQUENCED: This message is reliable and will arrive in the sequence you sent it. Out or order messages will be dropped. Same overhead as UNRELIABLE_SEQUENCED.

* RELIABLE_ORDERED: This message is reliable and will arrive in the order you sent it. Messages will be delayed while waiting for out of order messages. Same overhead as UNRELIABLE_SEQUENCED.

* RELIABLE: The message is sent reliably, but not necessarily in any order. Same overhead as UNRELIABLE.

* UNRELIABLE_SEQUENCED: Regular UDP with a sequence counter. Out of order messages will be discarded. This adds an additional 13 bits on top what is used for UNRELIABLE.

* UNRELIABLE: Same as regular UDP, except that it will also discard duplicate datagrams. RakNet adds (6 to 17) + 21 bits of overhead, 16 of which is used to detect duplicate packets and 6 to 17 of which is used for message length.

