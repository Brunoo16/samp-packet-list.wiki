# Internal Packets
This page contains packets which are used by the RakNet layer itself.

# Incoming Packets

* ### ID_INTERNAL_PING - ID: 6
> **Parameters:** UINT8 Packet_ID, UINT32 send_ping_time

* ### ID_CONNECTED_PONG - ID: 9
> **Parameters:** UINT8 Packet_ID, UINT32 send_ping_time, UINT32 send_pong_time

* ### ID_REQUEST_STATIC_DATA - ID: 10
> **Parameters:** UINT8 Packet_ID

* ### ID_CONNECTION_REQUEST - ID: 11
> **Parameters:** UINT8 Packet_ID, UINT8 pass_length, char[] password

* ### ID_AUTH_KEY - ID: 12
> **Parameters:** UINT8 Packet_ID, UINT8 key_length, char[] key

* ### ID_RPC_MAPPING - ID: 17
> **Parameters:** UINT8 Packet_ID, UINT8 index

* ### ID_DETECT_LOST_CONNECTIONS - ID: 23
> **Parameters:** UINT8 Packet_ID

* ### ID_NEW_INCOMING_CONNECTION - ID: 30
> **Parameters:** UINT8 Packet_ID, UINT32 binary_address, UINT16 port

# Outgoing Packets

* ### ID_NO_FREE_INCOMING_CONNECTIONS - ID: 31
> **Parameters:** UINT8 Packet_ID

* ### ID_DISCONNECTION_NOTIFICATION - ID: 32
> **Parameters:** UINT8 Packet_ID

* ### ID_CONNECTION_LOST - ID: 33
> **Parameters:** UINT8 Packet_ID

* ### ID_CONNECTION_REQUEST_ACCEPTED - ID: 34
> **Parameters:** UINT8 Packet_ID, UINT32 binary_address, UINT16 port, UINT16 player_index, UINT32 server_challenge

* ### ID_CONNECTION_ATTEMPT_FAILED - ID: 35
> **Parameters:** UINT8 Packet_ID

* ### ID_CONNECTION_BANNED - ID: 36
> **Parameters:** UINT8 Packet_ID

* ### ID_INVALID_PASSWORD - ID: 37
> **Parameters:** UINT8 Packet_ID

* ### ID_MODIFIED_PACKET - ID: 38
> **Parameters:** UINT8 Packet_ID

* ### ID_RECEIVED_STATIC_DATA - ID: 41
> **Parameters:** UINT8 Packet_ID