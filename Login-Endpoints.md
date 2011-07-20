# Login Endpoints

## List logins
***

**GET http://api.adzerk.net/v1/login**

Here is the result of that call in JSON:

    {
      "PageNumber":1,
      "PageSize":10,
      "TotalPages":1,
      "TotalItems":1,
      "Items":[{
        "Id":1234,
        "Email":"test@adzerk.com",
        "Password":"somehashedpassword",
        "Name":"John Doe"
      }]
    }

## Create login
***

**POST http://api.adzerk.net/v1/login**

**Parameters**

You should submit the properties below wrapped in a 'login' object. For example, the following could be used to update a login:

Properties:

**Email** - string - The email used to login and used for alerts and notifications.

**Name** - string - Friendly name of the user used for display in the application.

**Password** - string - a SHA1 hashed version of the password to use.
_this will be changing to use a salt very soon_

The result will include the unique login ID that can be used to update or remove the login in the future. Here is a sample result:

    {
        "Id":1234,
        "Email":"test@adzerk.com",
        "Password":"somehashedpassword",
        "Name":"John Doe"
      }

## Update Login
***

**PUT http://api.adzerk.net/v1/login**

**Parameters**

You should submit the properties below wrapped in a 'login' object. For example, the following could be used to update a login:

Properties:

See the properties in the Create section above.

The result will include the unique login ID that can be used to update or remove the login in the future. Here is a sample result:

    {
      "Id":1234,
      "Email":"test@adzerk.com",
      "Password":"somehashedpassword",
      "Name":"John Doe"
    }

## Get Login
***

**GET http://api.adzerk.net/v1/login/12345**

**Parameters**

No parameters are needed. As long as the URL has the login Id and it belongs to your network, you'll receive the login object you requested.

The result will include the unique login ID that can be used to update the login in the future. Here is a sample result:

    {
      "Id":1234,
      "Email":"test@adzerk.com",
      "Password":"somehashedpassword",
      "Name":"John Doe"
    }