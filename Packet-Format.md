# Common Header
* Packet Sequence Number: 32 bits (unsigned integer)

Sequence Number increases by one with every packet sent

* Timestamp: 16 bits (unsigned integer)

* Packet Type: 3 bits (unsigned integer) 

# DATA packet

* Packet Sequence Number: 32 bits (unsigned integer)

* Timestamp: 16 bits (unsigned integer)

* Packet Type: 3 bits (unsigned integer) 

* Flags: 3 bits 

   (B)egin: 1 bit 

   (E)nd: 1 bit

   (O)rder: 1 bit

* Stream ID: 3 bit
* Drop Flags: 1 bit
* Drop Sequence Number: 5 bit
* Reserved: 1 bit
* Fragment Sequence Number: 16 bits

# REPAIR packet
* Packet Sequence Number: 32 bits (unsigned integer)

* Timestamp: 16 bits (unsigned integer)

* Packet Type: 3 bits (unsigned integer) 

# ACK packet
* Packet Sequence Number: 32 bits (unsigned integer)

* Timestamp: 16 bits (unsigned integer)

* Packet Type: 3 bits (unsigned integer) 