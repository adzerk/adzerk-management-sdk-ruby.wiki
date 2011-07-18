# Login Endpoints

## List logins
***

**GET http://api.adzerk.net/v1/23/login**

**Parameters**

Here is the result of that call in JSON:

## Create login
***

**POST http://api.adzerk.net/v1/23/login**

**Parameters**

Properties:

**Email** - string - The email used to login and used for alerts and notifications.

**Name** - string - Friendly name of the user used for display in the application.

**Password** - string - a SHA1 hashed version of the password to use.
_this will be changing to use a salt very soon_

The result will include the unique login ID that can be used to update or remove the login in the future. Here is a sample result:

## Update Login
***

**PUT http://api.adzerk.net/v1/23/login**

**Parameters**

Properties:
