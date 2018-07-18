# Common Header
* Packet Sequence Number: 32 bits (unsigned integer)

Sequence Number increases by one with every packet sent

* Timestamp: 16 bits (unsigned integer)

* Packet Type: 3 bits (unsigned integer) 

# Data packet

* Packet Sequence Number: 32 bits (unsigned integer)

* Timestamp: 16 bits (unsigned integer)

* Packet Type: 3 bits (unsigned integer) 

* Flags: 2 bits 

   (B)egin: 1 bit 

   (E)nd: 1 bit

* Stream ID: 3 bit
* Drop Flags: 1 bit
* Drop Sequence Number: 4 bit
* Reserved: 3 bit
* Fragment Sequence Number: 32 bits

# Repair packet
* Packet Sequence Number: 32 bits (unsigned integer)

* Timestamp: 16 bits (unsigned integer)

* Packet Type: 3 bits (unsigned integer) 
* Number of Source Symbols in the encoding window (NSS): 12 bits
* Reserved: 1 bit
* ESI of First Source Symbol in the encoding window, FSS_ESI: 32 bits

# Ack packet
* Packet Sequence Number: 32 bits (unsigned integer)

* Timestamp: 16 bits (unsigned integer)

* Packet Type: 3 bits (unsigned integer) 

# DataAck packet