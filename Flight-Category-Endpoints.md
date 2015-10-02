# Flight Category Endpoints

## Create a Category on a Flight
***

**POST http://api.adzerk.net/v1/flight/1234/category**

Flight categories are necessary for behavioral targeting. This endpoint adds a category to a flight.  

**Parameters**

You should post the properties below wrapped in a 'category' object. For example, the following could be used to create a new Category targeting:

    category={
      "Name":"stuff"
    }

Properties:

**Name** - string - The Name of your Category.

The result will include the unique Category ID that can be used to remove the Category from the Flight in the future.  Here is a sample result:

    {
      "Id":123,
      "Name":"stuff"
    }

curl:

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' http://api.adzerk.net/v1/flight/123456/category -d 'category={"Id":616145,"Name":"stuff"}'`


## List Categories for a Flight
***

**GET http://api.adzerk.net/v1/flight/1234/categories**

This endpoint lists all categories for a given flight.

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

curl:

`curl -X GET -H "X-Adzerk-ApiKey:708B86FBA86AEA4927A90B9A91BB00C43475" -H "Content-Type=application/x-www-form-urlencoded" http://api.adzerk.net/v1/flight/616145/categories`


## List Categories for a Network
***

**GET http://api.adzerk.net/v1/categories**

This endpoint lists all categories for your network.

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

curl:

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" http://api.adzerk.net/v1/categories`


## Delete Category From Flight
***

**GET http://api.adzerk.net/v1/flight/1234/category/123/delete**

This removes a category from a flight.

**Parameters**

No parameters are needed. As long as the URL has the Category Id and it belongs to your network, you'll receive the message:

`"Successfully Deleted"`

curl:

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" http://api.adzerk.net/v1/flight/12345/category/123/delete`