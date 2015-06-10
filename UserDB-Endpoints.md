<!-- # API: UserDB

Adzerk, 2015-03-09 -->

The UserDB API provides a window into the contents of UserDB for a publisher. It also includes methods to do cookie syncing and retargeting pixels.

## Full API

An API that will allow users to view and modify user records from userDB. This should use the same API Keys as the regular API.  The API key should be passed in as a host header.

### Custom Properties

To allow customers to store and access numerous custom properties we want to enable a free-form JSON object that can be set on the user and then accessed through Zerkel.

POST `http://engine.adzerk.net/udb/{networkId}/custom`

Data: JSON object

We will then replace the existing custom properties with the JSON object.

**technical notes**

We should store these properties as a separate document in Dynamo using their JSON document. It should have a unique GUID ID that is then set on the user object in UserDB. When retrieving a user if they have a customId property set we will need to retrieve the custom JSON from the separate database.

### User Interests

Future.

### Blocked Items

Future.

## Client API

### Read User from JavaScript

To enable integration with ados.js, this end-point will return the current users object as a JSON object.

`http://engine.adzerk.net/udb/{networkid}/read`

## Pixel API

Publishers need the ability to write to userDB from pixels to sync cookies, opt-out, or collect third party data (retargeting).

### Opt-out

We need to allow users to opt-out of userDB tracking. The odd thing is that we should actually store this in userDB.

`http://engine.adzerk.net/udb/{networkid}/optout/i.gif`

When this is called we should clear out their entire user record and then set a value of "optedOut" to true. We then need to check this value before setting any data and if it's set we should abort the write. We should also exclude this user from frequency capping.

### Retargeting

It's a powerful feature for publishers to be able to sell retargeting for advertisers. This simple pixel will create a new number set called Segments-{brandId} that contains each of the segments.

add:

`http://engine.adzerk.net/udb/{networkId}/rt/{brandId}/{segment}/i.gif`

### Cookie Syncing

To enable integrations with third parties you need to sync cookie values between the providers. For instance - if we wanted to send out an RTB request to Index we would need to have their userId to send along on the request.

To enable this we provide a pixel format that can be written to any page (by the third party, by the publisher, or by us) and sync those values.

`http://engine.adzerk.net/udb/{networkid}/sync/i.gif?partnerid=1&value=xxxxx`

This end point will read from the users existing cookie to get their userId - lookup the userId on UserDB - and then set the value for the partnerid.

### Cookie Setting

Enables customers who have a mobile app and a web client.  It takes an API-generated ID and sets it into a web cookie to allow access via a web client.

For example, say a customer like Strava creates a user ID via the API in their mobile experience.  Then when their user logs into their web experience, they can include (QUESTION: what a pixel link?) that will set the correct Adzerk cookie.  This will unify their mobile (or else API-based) experience with the typical web experience.

`http://engine.adzerk.net/udb/{networkId}/set/i.gif?userKey=xxxx`

### Interest Setting

To enable setting of behavioral interests for a user based on other activities there is a simple pixel that will add an interest to the user.

`http://engine.adzerk.net/udb/{networkId}/interest/i.gif?interest=xxxxxxxxx`
