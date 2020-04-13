# API

The following API is in place. Changes will be documented in this Wiki.

## Server
Servers must respond to the following instructions.
### Joining a party
A client wishes to join a party. He will then receive video updates (`play`, `pause`, `seek`) & party status updates (somebody joined or left the party).
```json
{
   "type":"join",
   "clientName":"clientXYZ",
   "partyId":"someId"
}
```
Leaving a party is handled when a Websocket closes. There is no specific instruction to leave a party.
### Forward instruction
The server may be asked to forward a instruction to all clients of a given party. Valid variants for `videoUpdate` are `play`, `pause` & `seek`.
```json
{
   "type":"forward",
   "partyId":"someId",
   "data":{
      "commandToForward":{
         "type":"videoUpdate",
         "data":{
            "variant":"play",
            "tick":1000,
            "peer":"Somebody"
         }
      }
   }
}
```

## Clients
Clients must respond to the following instructions:

### Video Instruction
The server can tell clients to `play`, `pause` or `seek` within the context of the video currently present in the client's tab's DOM. 
```json
{
   "type":"videoUpdate",
   "data":{
      "variant":"playPause",
      "tick":1000,
      "peer":"Somebody"
   }
}
```

### Update Party State
The server can instruct clients to update their party state. Among other things, this tells the client which peers are currently present in the party and what Website they're currently on.
```json
{
   "type":"partyStateUpdate",
   "data":{
      "partyState":{
         "isActive":true,
         "partyId":"someId",
         "peers":[
            {
               "uuid":"someUUID",
               "clientName":"clientXYZ",
               "currentlyWatching":"www.youtube.com"
            }
         ]
      }
   }
}
```