The RoboRebels Scouting Server app uses custom Bluetooth sockets and a custom protocol to improve file transfer reliability. This custom protocol includes two different sections:

* A header
* A body

The header is a pre-defined length, as discussed below. The structure of the body, however, is variable and will change based on the type of data being exchanged.

## Header

The header includes one field: an action/event field. This field has a length of 2 bytes (16 bits), meaning the total length of the header section is also 2 bytes (16 bits). Below is a table of all of the options for parameters in this field. Further down in this document, each action/event is described in more detail.

| Short Value | Action/Event Name    | Description                                                                                                                                                             |
|-------------|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1           | MESSAGE_FILE         | Command used when a file is being transferred                                                                                                                            |
| 2           | MESSAGE_SCOUT_CHANGE | Command sent from scouting client tablets to the scouting server when the scouter name changes either because of a client-initiated change or a server-initiated change |
| 3           | MESSAGE_SCOUT_SET    | Command sent from the scouting server tablet to suggest a change in scouter name on a scouting client tablet                                                            |
| 4           | MESSAGE_TEAM_CHANGE  | Command sent from scouting client tablets to the scouting server when the target team changes either because of a client-initiated change or a server-initiated change  |
| 5           | MESSAGE_TEAM_SET     | Command sent from the scouting server tablet to suggest a change in the target team on a scouting client tablet                                                         |

## Body

The body structure is variable and changes based on the type of data that is being exchanged. In other words, the action/event determines the structure of the body. In order to read from the protocol, one must first read the header and the action/event field and then use the data from that field to execute different algorithms for each action/event. Below are descriptions of the structure of each action/event type.

### MESSAGE_FILE

The first 20 bytes (160 bits) represent the SHA-1 checksum that was calculated on the client side tablet. The next 50 bytes (400 bits) represent the file name of the incoming file without the file extension. The server app automatically appends a ".csv" file extension to the file name read from this field. The next 4 bytes (32 bits) are an int that represents the amount of bytes in the incoming file. Based on this information, the server app automatically allocates a byte array with the length analogous to the int received in this field. This means that the next variable amount of bytes are the file itself. After the file is received, a new SHA-1 checksum is calculated and compared with the one originally received.