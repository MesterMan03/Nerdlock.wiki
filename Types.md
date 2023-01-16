# Nerdlock data types

## Overview
This page explains the different data structures found in the Nerdlock protocol.

The client is required to follow these structures when communicating with a Nerdlock server.

The types are ordered in 3 categories: coming from server (as a response to an API call), going to server (as a request from the client) and always encrypted (only read by clients, server never has access to the data).

> **Note**
> These structures are what the client and server exchange with each other, but the server or the client might store them differently.

## Typical values
Most of the IDs listed here (unless specified) are Snowflakes with the epoch set to 1640995200 (Saturday, January 1, 2022 12:00:00 AM).

Most of the encrypted data listed here (unless specified) are structured like this: **initialization vector encoded in Base64**.**encrypted payload using AES256-GCM encoded in Base64**.

Example: `VGhpcyBpc24ndCBhY3R1YWxseSB0aGF0IHJhbmRvbSBkYXRhIGxvbA==.UmFuZG9tIGRhdGEgZ28gYWRmenNpODM3NDgzNFZERsOJTETDiUbDlg==`

## Coming from server
These structures are found in server responses.

### NerdMessage
A NerdMessage object describes a message on Nerdlock.

Properties:
1. authorId: A string of the user's ID who created this message.
2. roomId: A string of the room's ID this message was sent in.
3. messageId: A string of the message's ID.
4. content: A string of the encrypted NerdMessageContent.
5. signature: A string of the ECDSA+P-521 signature for the content, signed by the author's private identity key encoded in Base64.
6. attachments: An array of strings containing the IDs of the attachments that are connected to this message.
7. createdAt: A number of the message's creation date in epoch milliseconds.
8. lastModifiedAt: A number of when the message was last modified in epoch milliseconds. [same as createdAt if it hasn't been modified yet]

Example:
```javascript
{
  "roomId": "7013249046974370816",
  "messageId": "7013272807475844096",
  "authorId": "7010000544257348608",
  "content": "I1yb7Cu3w2KbMjKnxK10u4dhIrlItndhguMsNKxrgh4=.9TJHXAOKCr7rSbdFHxZw1b0CHmZzv5k7PobEWTM=",
  "attachments": ["7013274383238108160"],
  "signature": "AEqKPl+6RZ0anhiqVVoudviMuOcWzk+F3U0CDLgR3H93r6tOnG7oLzJNqwGQGtPpWiTNQJsANGuosCzUDSO57CP8ACY9CNqA97sCWZmRp4b2MdfMaQjwkEmXMrOBhHvxGaX5K9Q8UYgJlek83KEn+0BjUEy3hAc0fZV6q8VmfMPFnfJT",
  "createdAt": 1673735532810,
  "lastModifiedAt": 1673735532810
}
```

### NerdSecretRequest
A NerdSecretRequest object describes an X3DH request after person A has already requested data from person B and now waiting for them to finish the X3DH protocol run.
For more information, refer to [the original specification](https://signal.org/docs/specifications/x3dh/#receiving-the-initial-message)

Properties:
1. from: A string of the user's ID this request is coming from.
2. ephemeralKey: A Base64 encoded string of the requesting user's public ECDH+P-521 ephemeral key.
3. identityKey: A Base64 encoded string of the requesting user's public ECDH+P-521 identity key.
4. preMessage: The encrypted premessage. The requested user is supposed to decrypt it after the secret key has been derived to verify if the protocol run has succeeded.

    A premessage must have the following JSON format:
    1. userId: Same as *from* in the original request.
    2. identity: Same as *identityKey* in the original request.

    A client should make sure these values match with the original request after it has successfully decrypted the premessage. If at least one of them doesn't match, the client should immediately abort the protocol run and raise an error.
5. otKeyId: A number of the used one time key's ID (from 0 to 49).
6. id: A random UUID to help identify requests, but it doesn't have any role in the actual X3DH protocol.

Example:
```javascript
{
    "from": "7010000465958081536",
    "ephemeralKey": "BADVEtsXNrZcOzQpfULI3iZqlL4bZazjQ0zMk04wEPAriooLbkvFlv+Vd4V5RX+RA6EUKkxf+uZUje3jHXQE+febuQE3vjZlJa+8LwRQOVgUh9RcXexLsbwJOk8uMBX5qqb1z12PFHqDY7xT+jNOtm37h3FdubiKfOYhbyGoSgo1llAmow==",
    "preMessage": "sDN8bXxQ43RYEnvq4SeyQa4sImWJ5wLObJHly/OLXjPgepJEg+P7jy/Vr232gGZIJLdTFmIuI/SX8mD48WtF2w==.WYPcciVPV1YMnKGnYzmiTd2Wdl1aRh/2UnG9D2s3i3Y=.Gj30gkOrSx6WXV9LcplVZOLlednHmfcNBESs5MbmHmppOdAkGuCexYiAPcg9M/HxmNHakOMKfessW6EWyp7CSUEqIW7snKsMjt4uZp5zmd3ySk6/usDgOGPaQecYCmuqV0hl7Um87K/0tEDsiJJjzsx2S+CH6lsDARR/riPbPhDgjHljSOoMLHbuvB63SlT0/1C2QBF/yYc3IGdhrttdgmhUfQ7se2dUMhtsgNFgHjHBLiokhuO3+hkcA06aOoKw0sNRDge6YCh450UN/mnUC7udRE+kb7TOtV0LM0yG11Wbs5OL2u4JSnBbAnGA9pLRXYg=",
    "identityKey": "BACZFvKiSb4+/OmboZ8NjwThQU/5nwtCqZy/9m4XCuDXH1k9AjumPnxuPthLm53KRKUBu0q6reo5dFtGE9FPmVf4vAGjBpoFqUjpcvqdssAaz0zHS10D9xPWL5lzi2WE1LTD43+IFEfmG0w/vMePH1bZeO33X8/GZLxmoNaxr9fjSh9mFA==",
    "otKeyId": 40,
    "id": "1eb9824a-bf19-4459-9f0c-3438e73f3064"
}
```

### NerdSecretMessage
A NerdSecretMessage object describes a message that has been encrypted with a key previously created using the X3DH algorithm.

Properties:
1. from: A string of the user's ID who created this message.
2. message: An encrypted NerdSecretMessageData object

Example:
```javascript
{
    "from": "7010000465958081536",
    "message": "21k0KDnSk6gxNc9fOb/ydzgiSmyHcDewj3qFOf6Pj+I=.YzGN/dhHQxvokz/hr7NkBLHE0rma2ZN192mZDxwHFw3STrQ+q9aM4AiGh8dQQK2JJn45/OpJVUF0yogSr5MYvneLFq7QeI8C/BbCUYW57XsVVCaS9ZCxyB6DirpwIDwG/ygdNiqpOzPykGTGeQsu8q0sEgvAhebVdhJPGqAGwBRHE/tbUgDEd+B4LKNcJAn6N1uQ2sJ4g3P/uzav50q66P4fbDCU3Q=="
}
```

## Always encrypted
These structures are always encrypted on the server and only the client has access to them.

### NerdSecretMessageData
A NerdSecretMessageData object describes a NerdSecretMessage's actual content.

Properties:
1. type: A string to tell the client what data it should expect. Can contain any value to extend client functionality, although there are some values that every client should implement.
Also, the client should raise an error if it detects a type it doesn't support.
2. data: A string containing any value, which the client can interpret differently based on type.

Example:
```javascript
{
    "type": "roomInvite",
    "data": "{'roomId':'7010000574099821568','roomSecret':'XK/mft4xFlivks6a1/4HiFB57EBAD+YMERgf7SZHjl4=','roomName':'This is a test room'}"
}
```

#### Possible types for NerdSecretMessageData
These types should be implemented in every Nerdlock client and must not be modified.

##### roomInvite
The type "roomInvite" is used to invite a user. It contains the room secret that allows the invited user to read and send messages.

Properties:
1. roomId: The ID of the room the user was invited to.
2. roomSecret: The 32-byte secret of the room encoded in Base64.
3. roomName: The name of the room the user was invited to.

Example:
```javascript
{
    "type": "roomInvite",
    "data": "{'roomId':'7010000574099821568','roomSecret':'XK/mft4xFlivks6a1/4HiFB57EBAD+YMERgf7SZHjl4=','roomName':'This is a test room'}"
}
```