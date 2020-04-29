# API

The following API is in place. Changes will be documented in this Wiki.

## Server
Servers must act on the following instructions.
### Join a party instruction
A client wishes to join a party. He thereby subscribes to video updates (`play`, `pause`, `seek`) & party state updates (e.g. when somebody joins or leaves the party).
```json
{
   "type":"join",
   "data":{
      "guid":"client-guid",
      "partyId":"someId",
      "clientState":{
         "uuid":"client-party-uuid",
         "clientName":"clientXYZ",
         "currentlyWatching":"www.youtube.com",
         "favicon":"https://example.com/favicon.ico",
         "videoState":{
            "paused":"true",
            "currentTime":0
         }
      }
   }
}
```
Leaving a party is handled when a Websocket closes. There is no specific instruction to leave a party.
### Forward instruction
The server may be asked to forward a instruction to all clients of a given party. The server will forward instructions of type `videoUpdate`, of which valid variants are `play`, `pause` & `seek`, as well as instructions of type `chatMessage`. Note that the server checks the `type` of forward commands and restricts it to `chatMessage` and `videoUpdate` in order to prevent unauthorized commands from being forwarded. Furthermore, the server will add a `peer` to `commandToForward.data`, so that clients can figure out who the command originates from.
```json
{
   "type":"forward",
   "data":{
      "commandToForward":{
         "type":"videoUpdate",
         "data":{
            "variant":"play",
            "tick":1000
         }
      }
   }
}
```
### Client Update Instruction
Clients can send this instruction, if they wish to update their client state.

```json
{
   "type":"clientUpdate",
   "data":{
      "newClientState":{
         "currentlyWatching":"www.youtube.com",
         "favicon":"https://example.com/favicon.ico",
         "videoState":{
            "paused":"true/false",
            "currentTime":2345
         }
      }
   }
}
```

## Clients
Clients must act on the following instructions:

### Set UUID instruction
The server responds to a client's join request with the Set UUID instruction. This is necessary so that the client can identify himself using his `uuid`.
```json
{
   "type":"setUUID",
   "data":{
      "uuid":"unique-party-identifier"
   }
}
```

### Video Update Instruction
The server can tell clients to `play`, `pause` or `seek` within the context of the video currently present in the client's tab's DOM. 
```json
{
   "type":"videoUpdate",
   "data":{
      "variant":"playPause",
      "tick":1000,
      "peer":{
         "uuid":"client-party-uuid"
      }
   }
}
```

### Party State Update Instruction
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
               "uuid":"client-party-uuid",
               "clientName":"clientXYZ",
               "currentlyWatching":"www.example.com",
               "videoState":{
                  "paused":"true/false",
                  "currentTime":2345
               }
            }
         ]
      }
   }
}
```