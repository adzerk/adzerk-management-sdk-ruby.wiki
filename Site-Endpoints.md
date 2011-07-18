# Site Endpoints

## List sites
***

**GET http://api.adzerk.net/v1/23/site**

**Parameters**

Here is the result of that call in JSON:

`{"PageNumber":1,"PageSize":10,"TotalPages":1,"TotalItems":2,"Items":[{"Id":1234,"Title":"Test Site","Url":"http://adzerk.com","PublisherAccountId":123},{"Id":2345,"Title":"Test iPhone App","Url":"http://demo.adzerk.net","PublisherAccountId":234}`

## Create login
***

**POST http://api.adzerk.net/v1/23/login**

**Parameters**

Properties:

**Title** - string - The name used to describe the site.

**Url** - string - The address link to the new site.

**PublisherAccountId** - integer - (optional) - The Id for the publisher account you want linked to this site. This field is optional. Only set it if you know for certain what publisher account should be linked. It can be obtained using the Publisher endpoints. If you try to set the id to a publisher account not linked to your network, it will not be set.

The result will include the unique login ID that can be used to update or remove the login in the future. Here is a sample result:

## Update Login
***

**PUT http://api.adzerk.net/v1/23/login**

**Parameters**

Properties:
