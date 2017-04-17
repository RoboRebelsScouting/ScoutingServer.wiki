The RoboRebels Scouting Server app uses custom Bluetooth sockets and a custom protocol to improve file transfer reliability. This custom protocol includes two different sections:

* A header
* A body

The header is a pre-defined length, as discussed below. The structure of the body, however, is variable and will change based on the type of data being exchanged.

## Header

The header includes one field: an action/event field. This field has a length of 2 bytes (16 bits), meaning the total length of the header section is also 2 bytes (16 bits). Below is a table of all of the options for parameters in this field. Further down in this document, each action/event is described in more detail.

| Short Value | Action/Event Name | Origin / Recipient | Description |
|-------------|-------------------|--------------------|-------------|
| 1           | [`MESSAGE_MATCH_FILE`](#message_match_file) | Client -> Server | Sends a match file in .csv form |
| 2           | [`MESSAGE_SCOUT_CHANGE`](#message_scout_change) | Client -> Server | Sent when a scouter name has changed |
| 3           | `MESSAGE_SCOUT_SET` | Server -> Client | Sent to request a change in scouter name |
| 4           | [`MESSAGE_TEAM_CHANGE`](#message_team_change) | Client -> Server | Sent when a target team has changed  |
| 5           | [`MESSAGE_TEAM_SET`](#message_team_set) | Server -> Client | Sent to request a change in target team |
| 6           | [`MESSAGE_TEAM_REQUEST`](#message_team_request) | Client -> Server | Requests the assigned robot number for a given alliance, position, and match number |

## Body

The body structure is variable and changes based on the type of data that is being exchanged. In other words, the action/event determines the structure of the body. In order to read from the protocol, one must first read the header and the action/event field and then use the data from that field to execute different algorithms for each action/event. Below are descriptions of the structure of each action/event type.

### `MESSAGE_MATCH_FILE`

1. 20 bytes (160 bits) : SHA-1 Checksum
2. 50 bytes (400 bits) : File name without file extension
> The server app will automatically append a ".csv" file extension to the file name sent here
3. 4 bytes (32 bits) : File length in bytes
> The server app currently has a file size limit of 16000 bytes; if the client exceeds this limit it will be disconnected and the server will free up all related resources
4. _Variable length based on section 3_ : CSV File

### `MESSAGE_SCOUT_CHANGE`

1. 2 bytes (16 bits) : Scout name length in bytes
2. _Variable length based on section 1_ : Scout name

### `MESSAGE_TEAM_CHANGE`

1. 4 bytes (32 bits) : FRC Team Number of the team being scouted

### `MESSAGE_TEAM_SET`

When a client receives this message from the server, it should display a dialog allowing the end user to either decline or accept the suggestion to change the target team name.
> Note that this does not guarantee that the team name will be changed on the client side, it will only _suggest_ such a change to the end user
1. 4 bytes (32 bits) : FRC Team Number of the team to request as a target team

### `MESSAGE_TEAM_REQUEST`

The client should submit a request using this spec after every match to assign the scouter a robot. The server, assuming it has already downloaded a match schedule, will reply by sending a [`MESSAGE_TEAM_SET`](#message_team_set) to the client tablet.
> Note that this is only a _request_ and, as such, there is no guarantee that the server will reply (ex. in the event that the specified match does not exist or the server has no downloaded match schedule)
1. 1 byte (8 bits) : Alliance of the client tablet (red = 0, blue = 1)
2. 1 byte (8 bits) : Position of the client tablet (1, 2, or 3)
3. 2 bytes (16 bits) : Match number to queue