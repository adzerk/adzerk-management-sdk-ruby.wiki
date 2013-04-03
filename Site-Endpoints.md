# Site Endpoints

## List Sites
***

**GET http://api.adzerk.net/v1/site**

Here is the result of that call in JSON:

    {
      "PageNumber":1,
      "PageSize":10,
      "TotalPages":1,
      "TotalItems":2,
      "Items":[{
        "Id":1234,
        "Title":"Test Site",
        "Url":"http://adzerk.com",
        "PublisherAccountId":123
      },
      {
        "Id":2345,
        "Title":"Test iPhone App",
        "Url":"http://demo.adzerk.net",
        "PublisherAccountId":234
      }]
    }

## Create Site
***

**POST http://api.adzerk.net/v1/site**

**Parameters**

You should post the properties below wrapped in a 'site' object. For example, the following could be used to create a new site:

    "site":{
      "Url":"http://www.adzerk.com",
      "Title":"Test Site"
    }

Properties:

**Title** - string - The name used to describe the site.

**Url** - string - The address link to the new site.

**PublisherAccountId** - integer - (optional) - The Id for the publisher account you want linked to this site. This field is optional. Only set it if you know for certain what publisher account should be linked. It can be obtained using the Publisher endpoints. If you try to set the id to a publisher account not linked to your network, it will not be set.

The result will include the unique site ID that can be used to update or remove the site in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test Site",
      "Url":"http://www.adzerk.com",
      "PublisherAccountId":123
    }

## Update Site
***

**PUT http://api.adzerk.net/v1/site/12345**

**Parameters**

You should submit the properties below wrapped in a 'site' object. For example, the following could be used to update a site:

    "site":{
      "Id":12345,
      "Url":"http://www.adzerk.com",
      "Title":"Test Site"
    }

Properties:

See the properties in the Create section above.

The result will include the unique site ID that can be used to update or remove the site in the future. Here is a sample result:

    {
      "Id":12345,
      "Title":"Test Site",
      "Url":"http://www.adzerk.com",
      "PublisherAccountId":123
    }

## Get Site
***

**GET http://api.adzerk.net/v1/site/12345**

**Parameters**

No parameters are needed. As long as the URL has the site Id and it belongs to your network, you'll receive the site object you requested.

The result will include the unique site ID that can be used to update or remove the site in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test Site",
      "Url":"http://www.adzerk.com",
      "PublisherAccountId":123
    }
