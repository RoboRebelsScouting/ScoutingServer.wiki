The RoboRebels Scouting Server app uses custom Bluetooth sockets and a custom protocol to improve file transfer reliability. This custom protocol includes two different sections:
* A header
* A body

The header is a pre-defined length, as discussed below. The structure of the body, however, is variable and will change based on the type of data being exchanged.

## Header

The header includes one field: an action/event field. This field has a length of 2 bytes (8 bits), meaning the total length of the header section is also 2 bytes (8 bits). Below is a table of all of the options for parameters in this field. Further down in this document, each action/event is described in more detail.

| Short Value | Action/Event Name    | Description                                                                                                                                                             |
|-------------|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1           | MESSAGE_FILE         | Command used when a file is being transferred                                                                                                                            |
| 2           | MESSAGE_SCOUT_CHANGE | Command sent from scouting client tablets to the scouting server when the scouter name changes either because of a client-initiated change or a server-initiated change |
| 3           | MESSAGE_SCOUT_SET    | Command sent from the scouting server tablet to suggest a change in scouter name on a scouting client tablet                                                            |
| 4           | MESSAGE_TEAM_CHANGE  | Command sent from scouting client tablets to the scouting server when the target team changes either because of a client-initiated change or a server-initiated change  |
| 5           | MESSAGE_TEAM_SET     | Command sent from the scouting server tablet to suggest a change in the target team on a scouting client tablet                                                         |