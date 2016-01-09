Packets have a header which help route it through the different subsystems that handle the game's communications. Here's what is known about the header so far:

|name|size|description|
|----|----|-----------|
|Unknown 1|8 bytes|Unknown.|
|Service ID|2 bytes|Lets AoEO know which sub-system this packet belongs to.|
|Content Size|4 bytes|Size (in bytes) of the content (not including the header).|
|[[Packet Type|https://github.com/luciano7/aoeo/wiki/Packet-Types]]|1 byte|Packet type - lets AoEO know what kind of packet this is.|
|Request ID|1 byte|Request ID - the ID number for the request - responses should (mostly) respond using the same ID so AoEO knows to send the response back to its originator.