#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#log-in-endpoints) for the new page.     

##Deprecated instructions

Logins are users in an Adzerk account.

List logins
***

**GET https://api.adzerk.net/v1/login**

This returns a list of all users in your account.

### Response

Here is the result of that call in JSON:

    {  
        "page":1,
        "pageSize":10,
        "totalPages":2,
        "totalItems":15,
        "items":[  
            {  
                "Id":1234,
                "Email":"ddraper@adzerk.com",
                "Password":"",
                "Name":"Don Draper"
            },...

Note that passwords are not returned in the response, but are represented by empty strings.

### Adding Pagination

You can paginate the list of logins. To paginate the logins, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/login?pageSize=50```

This returns the second page of 25 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" 'https://api.adzerk.net/v1/login?pageSize=25&page=2'```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the logins in your network.

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/login`


## Create login
***

**POST https://api.adzerk.net/v1/login**

This adds a new user to your account. 

### Parameters

You should submit the properties below wrapped in a 'login' object. For example, the following could be used to update a login:

```
login=
{  
    "Id":19290,
    "Email":"ddraper@adzerk.com",
    "Name":"Don Draper",
    "Password":"password"
}
```

### Properties:

**Email** - string - The email used to login and used for alerts and notifications. The API doesn't validate for domains or `@`, but if these are not included the user will not receive emails from Adzerk, including newsletters and ad serving alerts. **Required**

**Name** - string - Friendly name of the user used for display in the application.

**Password** - string

The result will include the unique login ID that can be used to update or remove the login in the future. **Required** 

### Response

Here is a sample result:

    {
        "Id":1234,
        "Email":"ddraper@adzerk.com",
        "Password":"password",
        "Name":"Don Draper"
    }

If a user with that email address already exists, a new login will not be created and the API will return: `{"message":"\"There is already an account associated with this email\""}`

Note that the password will be returned as plaintext! Do **not** use this endpoint without https!

### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/login -d 'login={"Email":"ddraper@adzerk.com","Name":"Don Draper","Password":"password"}'`


## Update Login
***

**PUT https://api.adzerk.net/v1/login/1234**

This updates the name, email address, or password of a user.

### Parameters

You should submit the properties below wrapped in a 'login' object. For example, the following could be used to update a login:

```
login=
{  
    "Id":19290,
    "Email":"ddraper@adzerk.com",
    "Name":"Don Draper",
    "Password":"password"
}
```

### Properties

See the properties in the Create section above.

### Response

The result will include the unique login ID that can be used to update or remove the login in the future. Here is a sample result:

    {
      "Id":1234,
      "Email":"ddraper@adzerk.com",
      "Password":"",
      "Name":"Don Draper"
    }

The password will be returned as an empty string. When sending passwords, do **not** use this endpoint without https!

### curl

`curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/login/1234 -d 'login={"Id":19290,"Email":"ddraper@adzerk.com","Name":"Don Draper","Password":"password"}'`


## Get Login
***

**GET https://api.adzerk.net/v1/login/12345**

This returns the data for a specific user.

### Parameters

No parameters are needed. As long as the URL has the login Id and it belongs to your network, you'll receive the login object you requested.

### Response

The result will include the unique login ID that can be used to update the login in the future. Here is a sample result:

    {
      "Id":1234,
      "Email":"ddraper@adzerk.com",
      "Password":"",
      "Name":"Don Draper"
    }

### curl

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/login/1234`