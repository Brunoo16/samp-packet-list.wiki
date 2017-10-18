# What is RPC?

Remote Procedure Call (RPC) is a protocol used to request a service from a client located in another computer on a network without having to understand the network's details.

Say you exploded a player, the server will be sending an RPC to the client requesting the explosion to be created.

The client also sends Remote Procedure Calls back. Say you entered a vehicle, your client will send an enter notification to the server, in that case, an RPC informing such event (RPC_EnterVehicle) will be sent.

So, RPCs sent by the server to the client are called incoming RPCs, and RPCs sent by the client to the server are called outcoming RPCs.