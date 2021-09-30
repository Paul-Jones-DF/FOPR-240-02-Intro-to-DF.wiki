* RAID: Random array of independent disks. using multiple disks to quicker access files
* Raid 0: splitting files up between disks
* * Doesn't check for errors, no redundancies, Increases speed of the read and write
* Effective logical capacity: the amount of space you can use off of a disk
* Raid 1:duplicates files between disks, mirrors two disks
* * Redundancies, no error checking, same data on both hard drives.
* Raid 2: split up the files between disks along with mirroring disks
* * minimum 3 disks, very redundant, strips bit by bit. Slow, requires all disks spinning, obsolete
* Raid 3: has one dedicated parody disk
* * operates at Byte level, requires multiple disks, single fault tolerance, all disks spinning in unison, not as fast as raid 0
* XOR: raid parity which communicates and verifies files. works with any number of input and output. allows you to recreate missing files using all other parts of the file
* Example of XOR encryption
* * A: 01101000 01101001
* * B: 01010010 01000101
* * C: 00111010 00101100
* * A: 01101000 01101001
* Raid 4: same setup as raid three multiple disks and a parity disk, operates above the byte level making it faster than raid 3
* * puts large amount of strain on the parody disk leading it to increases failure rate. fault tolerance, minimum of three disks, obsolete
* Raid 5: spread parodies over all disks within the system
* * Doesn't stress a singular disk unlike raid 4, not as fast as raid o. Most common RAID configuration, but cant protect against more than one hard drive failure
* raid 6: uses two disks for error correction and parody spread over multiple disks.
* * can recreate disks even if two disks fail, requires even more disks to use. Not common compared to raid 5.
