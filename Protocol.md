# Nerdlock protocol

## Overview
The Nerdlock protocol is based on a REST API over HTTP. All the routes are usually under *website origin*/_nerdlock/.

This page will go through all the possible routes on the latest Nerdlock server version.

## /_nerdlock/
The main entry point of the Nerdlock routes.

### /_nerdlock/ GET

This route returns a simple "Hello World!" message, but doesn't actually have any use in functionality.

Response:
1. message: A string containing "Hello World!"

Example:
```javascript
// https://nerd.mester.info/_nerdlock/
{"message": "Hello World!"}
```

### /_nerdlock/info GET

This route returns basic information about the server, such as the version and if registration is allowed.

Response:
1. version: A string of the server's version.
2. regAllowed: A boolean, true if the server allows registration and false if it doesn't.

Example:
```javascript
// https://nerd.mester.info/_nerdlock/info
{"version": "b1.0.4", "regAllowed": false}
```

### /_nerdlock/sse GET

This route serves as an SSE (Server-sent events) location, which returns important data such as updated user presence, new messages etc. to the client.

It is required for clients to connect to this route to make sure they're getting data real time.

Search query:
1. [required] auth: The access token of the user for authentication purposes, the connection will fail if this is left out

Response:
A text/event-stream response that follows the Server-sent events specification

Example:
```javascript
// https://nerd.mester.info/_nerdlock/sse?auth=whateverhere

retry: 1000

:Welcome to Nerdlock, Mester!

:

:

event: userPresence
data: {"userId":"7010000465958081536","online":true}
```

#### Possible SSE data types
This section lists all the possible event types that could come from the SSE route.

##### userPresence
Response data:
1. userId: A string of the affected user's ID.
2. online: A boolean with the online status of the user (true if the user is online and false otherwise).

Example:
```javascript
event: userPresence
data: {"userId":"7010000465958081892","online":false}
```

##### newMessage
Response data:
A NerdMessage object

Example
```javascript
event: newMessage
data: {"roomId": "7013249046974370816", "messageId": "7013272807475844096", "authorId": "7010000544257348608", "content": "I1yb7Cu3w2KbMjKnxK10u4dhIrlItndhguMsNKxrgh4=.9TJHXAOKCr7rSbdFHxZw1b0CHmZzv5k7PobEWTM=", "attachments": ["7013274383238108160"], "signature": "AEqKPl+6RZ0anhiqVVoudviMuOcWzk+F3U0CDLgR3H93r6tOnG7oLzJNqwGQGtPpWiTNQJsANGuosCzUDSO57CP8ACY9CNqA97sCWZmRp4b2MdfMaQjwkEmXMrOBhHvxGaX5K9Q8UYgJlek83KEn+0BjUEy3hAc0fZV6q8VmfMPFnfJT", "createdAt": 1673735532810, "lastModifiedAt": 1673735532810}
```

##### secretRequest
Response data:
A NerdSecretRequest object

Example
```javascript
event: secretRequest
data: {"from": "7010000465958081536", "ephemeralKey": "BADVEtsXNrZcOzQpfULI3iZqlL4bZazjQ0zMk04wEPAriooLbkvFlv+Vd4V5RX+RA6EUKkxf+uZUje3jHXQE+febuQE3vjZlJa+8LwRQOVgUh9RcXexLsbwJOk8uMBX5qqb1z12PFHqDY7xT+jNOtm37h3FdubiKfOYhbyGoSgo1llAmow==", "preMessage": "sDN8bXxQ43RYEnvq4SeyQa4sImWJ5wLObJHly/OLXjPgepJEg+P7jy/Vr232gGZIJLdTFmIuI/SX8mD48WtF2w==.WYPcciVPV1YMnKGnYzmiTd2Wdl1aRh/2UnG9D2s3i3Y=.Gj30gkOrSx6WXV9LcplVZOLlednHmfcNBESs5MbmHmppOdAkGuCexYiAPcg9M/HxmNHakOMKfessW6EWyp7CSUEqIW7snKsMjt4uZp5zmd3ySk6/usDgOGPaQecYCmuqV0hl7Um87K/0tEDsiJJjzsx2S+CH6lsDARR/riPbPhDgjHljSOoMLHbuvB63SlT0/1C2QBF/yYc3IGdhrttdgmhUfQ7se2dUMhtsgNFgHjHBLiokhuO3+hkcA06aOoKw0sNRDge6YCh450UN/mnUC7udRE+kb7TOtV0LM0yG11Wbs5OL2u4JSnBbAnGA9pLRXYg=", "identityKey": "BACZFvKiSb4+/OmboZ8NjwThQU/5nwtCqZy/9m4XCuDXH1k9AjumPnxuPthLm53KRKUBu0q6reo5dFtGE9FPmVf4vAGjBpoFqUjpcvqdssAaz0zHS10D9xPWL5lzi2WE1LTD43+IFEfmG0w/vMePH1bZeO33X8/GZLxmoNaxr9fjSh9mFA==", "otKeyId": 40, "id": "1eb9824a-bf19-4459-9f0c-3438e73f3064"}
```

##### secretMessage
Response data:
A NerdSecretMessage object

Example
```javascript
event: secretMessage
data: {"from": "7010000465958081536", "message": "21k0KDnSk6gxNc9fOb/ydzgiSmyHcDewj3qFOf6Pj+I=.YzGN/dhHQxvokz/hr7NkBLHE0rma2ZN192mZDxwHFw3STrQ+q9aM4AiGh8dQQK2JJn45/OpJVUF0yogSr5MYvneLFq7QeI8C/BbCUYW57XsVVCaS9ZCxyB6DirpwIDwG/ygdNiqpOzPykGTGeQsu8q0sEgvAhebVdhJPGqAGwBRHE/tbUgDEd+B4LKNcJAn6N1uQ2sJ4g3P/uzav50q66P4fbDCU3Q=="}
```