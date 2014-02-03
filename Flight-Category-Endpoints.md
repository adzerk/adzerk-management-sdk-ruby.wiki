# Flight Category Endpoints

## Create a Category on a Flight
***

**POST http://api.adzerk.net/v1/flight/1234/category**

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

## List Categories
***

**GET http://api.adzerk.net/v1/flight/1234/categories**

You can list all categories for a flight.

**GET http://api.adzerk.net/v1/categories**

Or you can list all categories for your network.

The result will look like this:

    {
      "PageNumber":1,
      "PageSize":10,
      "TotalPages":1,
      "TotalItems":2,
      "Items":[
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

## Delete Category From Flight
***

**GET http://api.adzerk.net/v1/flight/1234/category/123/delete**

**Parameters**

No parameters are needed. As long as the URL has the Category Id and it belongs to your network, you'll receive a "Successfully Deleted" message.
