# Client.js
#### Client.js is the file where all of the MPP.client functions, events, and variables are declared.
## List of Events
 - n (Note press/released) Parameters: **msg**``{ p: /* Participant */, n: {} }``
 - m (Cursor moved) Parameters: **msg**``{ p: /* Participant */, x: 0/* Position X */, y: 0/* Position Y */ }``
 - a (Message received) Parameters: **msg**``{ p: /* Participant */, a: ""/* Message Received */ }``
 - participant added (User joined room) Parameters: **msg**``{ p: /* Participant */, n: {} }``
 - participant removed (User left room)
 - ch (Channel updated) Parameters: **msg**``{ p: /* Participant */, ch: { _id: /* Channel Name */, settings: {}/* Channel Settings */ } }``
 - hi (Connected to server) Parameters: **msg**``{ u: /* Your participant */ }``
## Event Argument Explanation
### Work in progress...