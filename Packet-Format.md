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
* Reserved: 2 bit
* Drop Sequence Number: 5 bit
* Fragment Sequence Number: 32 bits

# Repair packet
* Packet Sequence Number: 32 bits (unsigned integer)

* Timestamp: 16 bits (unsigned integer)

* Packet Type: 3 bits (unsigned integer) 
* Reserved: 1 bit
* Number of Source Symbols in the encoding window (NSS): 12 bits
* ESI of First Source Symbol in the encoding window, FSS_ESI: 32 bits

# Ack packet
* Packet Sequence Number: 32 bits (unsigned integer)

* Timestamp: 16 bits (unsigned integer)

* Packet Type: 3 bits (unsigned integer) 
* Reserved: 3 bits 

* ACK Delay: 10 bits (unsigned integer) 

* Acknowledgement Number: 32 bits (unsigned integer) 

   Greatest Packet Sequence Number Received 

* Cumulative Acknowledgement Number: 32 bits (unsigned integer) 
   
* Timestamp Echo: 16 bits (unsigned integer)


# DataAck packet