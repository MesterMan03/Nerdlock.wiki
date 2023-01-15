# Nerdlock protocol

## Overview
The Nerdlock protocol is based on a REST API over HTTP. All the routes are usually under *website origin*/_nerdlock/.

This page will go through all the possible routes on the latest Nerdlock server version.

## /_nerdlock/
> /_nerdlock/ GET

This route returns a simple "Hello World!" message, but doesn't actually have any use in functionality.

Response:
1. message: A string containing "Hello World!"

Example:
```
https://nerd.mester.info/_nerdlock/
{"message": "Hello World!"}
```

> /_nerdlock/info GET

This route returns basic information about the server, such as the version and if registration is allowed.

Response:
1. version: A string of the server's version.
2. regAllowed: A boolean, true if the server allows registration and false if it doesn't.

Example:
```
https://nerd.mester.info/_nerdlock/info
{"version": "b1.0.4", "regAllowed": false}
```

> /_nerdlock/sse GET

This route serves as an SSE (Server-sent events) location, which returns important data such as updated user presence, new messages etc. to the client.
It is required for clients to connect to this route to make sure they're getting data real time.

Search query:
1. [required] auth: The access token of the user for authentication purposes, the connection will fail if this is left out

Response:
A text/event-stream response that follows the Server-sent events specification

Example:
```
https://nerd.mester.info/_nerdlock/sse?auth=whateverhere

retry: 1000

:Welcome to Nerdlock, Mester!

:

:

event: userPresence
data: {"userId":"7010000465958081536","online":true}
```