The RoboRebels Scouting Server app uses custom Bluetooth sockets and a custom protocol to improve file transfer reliability. This custom protocol includes two different sections:

* A header
* A body

The header is a pre-defined length, as discussed below. The structure of the body, however, is variable and will change based on the type of data being exchanged.

## Header

The header includes one field: an action/event field. This field has a length of 2 bytes (16 bits), meaning the total length of the header section is also 2 bytes (16 bits). Below is a table of all of the options for parameters in this field. Further down in this document, each action/event is described in more detail.

| Short Value | Action/Event Name    | Description                                                                                                                                                             |
|-------------|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1           | [MESSAGE_MATCH_FILE](#message_match_file) | Command sent from scouting client tablets to the scouting server when a .csv match file is ready to be sent                                                                                                                        |
| 2           | [MESSAGE_SCOUT_CHANGE](#message_scout_change) | Command sent from scouting client tablets to the scouting server when the scouter name changes either because of a client-initiated change or a server-initiated change |
| 3           | MESSAGE_SCOUT_SET    | Command sent from the scouting server tablet to suggest a change in scouter name on a scouting client tablet                                                            |
| 4           | [MESSAGE_TEAM_CHANGE](#message_team_change) | Command sent from scouting client tablets to the scouting server when the target team changes either because of a client-initiated change or a server-initiated change  |
| 5           | MESSAGE_TEAM_SET     | Command sent from the scouting server tablet to suggest a change in the target team on a scouting client tablet                                                         |
| 6           | [MESSAGE_TEAM_REQUEST](#message_team_request)| Command sent from the scouting client tablets to retrieve the assigned robot number for a given alliance, position, and match number                                                        |

## Body

The body structure is variable and changes based on the type of data that is being exchanged. In other words, the action/event determines the structure of the body. In order to read from the protocol, one must first read the header and the action/event field and then use the data from that field to execute different algorithms for each action/event. Below are descriptions of the structure of each action/event type.

### MESSAGE_MATCH_FILE

1. 20 bytes (160 bits) : SHA-1 Checksum
2. 50 bytes (400 bits) : File name without file extension
> The server app will automatically append a ".csv" file extension to the file name sent here
3. 4 bytes (32 bits) : File length in bytes
> The server app currently has a file size limit of 16000 bytes; if the client exceeds this limit it will be disconnected and the server will free up all related resources
4. _Variable length based on section 3_ : CSV File

### MESSAGE_SCOUT_CHANGE

1. 2 bytes (16 bits) : Scout name length in bytes
2. _Variable length based on section 1_ : Scout name

### MESSAGE_TEAM_CHANGE

1. 4 bytes (32 bits) : FRC Team Number of the team being scouted

### MESSAGE_TEAM_REQUEST

The client should submit a request using this spec after every match to assign the scouter a robot. The server, assuming it has already downloaded a match schedule, will reply with a robot number for a given alliance, position, and match number.
1. 1 byte (8 bits) : Alliance of the client tablet (red = 0, blue = 1)
2. 1 byte (8 bits) : Position of the client tablet (1, 2, or 3)
3. 2 bytes (16 bits) : Match number to queue