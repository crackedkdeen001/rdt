# Thoughts

## A-Output
The output is the sending data from the HTTP stack to the network layer so the message passed is going to be converted to a packet

### Things that need to be impelemented
- error checking with a cheksum
- an ack number (should be a global variable) (receiver)
- a sequence number (should be a global variable) (sender)

### First Implementation (No errors)
- generate a checksum
- set the seq number to be 0
- ack number to be 1
- 