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
- set the ack number to be 0
- reset increment the ack number only when the ack has been received from b


## Possible FailCases
- Timeout
- Packet gets corrupted(checksum changes)
- Sender tries to send a new packet when it hasn't received an acknoledgement yet
- Receiver times out sending an ACK back to the sender 


## Current Implementation (13/12/2026)
- Works well when the corruption rate and timeout is set to 0