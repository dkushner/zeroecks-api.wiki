## 1 Operation
Interaction with the API begins with an initial request on server startup to notify the API that a new operation has begun. 

##### Request
```json
POST /api/operations
```

##### Response
```json

```

## 2 Player
As players join the game or is involved in an event, the server should be notified of their presence.

##### Request
```json
POST /api/players
```

##### Response
```json
```

## 3 Hit
Whenever a target player or AI has been hit, notify the server of this event along with all of the relevant factors.

##### Request
```json
POST /api/hits
```

##### Response
```json
```