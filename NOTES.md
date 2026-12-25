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


## How I handled Packet Loss
- When a packet is first sent, a copy is made in the `A_last_sent_packet` variable before being sent to layer3, so if it timeouts without receiving an ACK, the `A_timerinterrupt` resends the packet and restarts the timer.
- On the B side, a variable `B_previously_received_packet` stores the last packet received so it can check if it is a duplicate packet. If it is, B sends the ACK back to the A without sending it to it's upper layer.
- The A then handles the duplicate ACK received from B by acknowledging it without doing anything.


## How I Handled Packet Corruption
- When B recieves a packet, it computes the checksum using the same algorithm used in A and compares it with the checksum in the packet. If they differ, B sends a NAK packet signalling a corrupt packet has been receieved.
- When A receives a packet, it first checks if it has been corrupted. If it has, it drops the packet and does not modify the sequence or ack number so `A_output` can send the same packet like a retry. The same thing happens with a NAK packet as well.