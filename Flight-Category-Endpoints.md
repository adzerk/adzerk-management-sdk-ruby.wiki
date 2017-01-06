#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#flight-categories-1) for the new page.     

##Deprecated instructions

Create a Category on a Flight
***

**POST https://api.adzerk.net/v1/flight/1234/category**

Flight categories are necessary for behavioral targeting. This endpoint adds a category to a flight.  

### Parameters

You should post the properties below wrapped in a 'category' object. For example, the following could be used to create a new Category targeting:

    category={
      "Name":"stuff"
    }

### Properties

**Name** - string - The Name of your Category.

### Response

The result will include the unique Category ID that can be used to remove the Category from the Flight in the future.  Here is a sample result:

    {
      "Id":123,
      "Name":"stuff"
    }


### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/flight/123456/category -d 'category={"Id":123456,"Name":"stuff"}'`


## List Categories for a Flight
***

**GET https://api.adzerk.net/v1/flight/1234/categories**

This endpoint lists all categories for a given flight.

### Response

The result will look like this:

    {
      "page":1,
      "pageSize":10,
      "totalPages":1,
      "totalItems":2,
      "items":[
        {
          "Id":123,
          "Name":"stuff"
        }
        {
          "Id":234,
          "Name":"more stuff"
        }
      ]
    }

### Adding Pagination

You can paginate the list of categories for a given flight. To paginate the categories, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/flight/12345/category?pageSize=50```

This returns the second page of 25 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" 'https://api.adzerk.net/v1/flight/12345/category?pageSize=25&page=2'```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the categories in the flight.

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/flight/123456/categories`


## List Categories for a Network
***

**GET https://api.adzerk.net/v1/categories**

This endpoint lists all categories for your network.

### Response

    {
        "page": 1,
        "pageSize": 10,
        "totalPages": 5,
        "totalItems": 43,
        "items": [
            {
                "Id": 123,
                "Name": "stuff"
            },...

### Adding Pagination

You can paginate the list of categories for a your network. To paginate the categories, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/categories?pageSize=50```

This returns the second page of 25 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" 'https://api.adzerk.net/v1/categories?pageSize=25&page=2'```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the categories in your network.

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/categories`


## Delete Category From Flight
***

**GET https://api.adzerk.net/v1/flight/1234/category/123/delete**

This removes a category from a flight.

### Parameters

No parameters are needed. 

### Response

As long as the URL has the Category Id and it belongs to your network, you'll receive the message:

`"Successfully Deleted"`

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/flight/12345/category/123/delete`