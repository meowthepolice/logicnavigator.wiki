[Session # for NV Port] 1 byte (eg 0x01)

[destination seq number] 4 bytes (all 0's if we've never had comms with destination, this doesn't cause a sequence mismatch)

[source seq number] 4 bytes (our sequence number)

[0x7e] terminator

**(start CRC checking area)**

[Session # for NV Port] 1 byte - first bit set to 1 if this contains controls (i.e. 0x81 instead of 0x01)

[0x00] <- not 100% sure, probably could have some flag bits but i haven't seen any yet

[8 bytes of data as per bitlist]

**(end CRC checking area)**

[16bit CRC] <- X-25 CRC (poly 0x1021, init 0xffff, refin=true, refout=true, xorout=0xffff, check=0x906e, residue=0xf0b8)

[0x7e]

