# Advertiser Endpoints

## List Advertisers
***

**GET http://api.adzerk.net/v1/advertiser**

Here is the result of that call in JSON:

    {
      "totalPages":1,
      "Items":[{
        "Title":"Test advertiser",
        "Id":123,
        "IsDeleted":false,
        "IsActive":true
      }]
    }

## Create Advertiser
***

**POST http://api.adzerk.net/v1/advertiser**

**Parameters**

You should post the properties below wrapped in a 'advertiser' object. For example, the following could be used to create a new advertiser:

    advertiser={
      "Title":"Test advertiser",
      "IsDeleted":false,
      "IsActive":true
    }

Properties:

**Title** - string - The name used to describe the advertiser. **Required.**

**IsDeleted** - boolean - (optional) - The property that determines if the advertiser is deleted.

**IsActive** - boolean - (optional) - The property that determines if the advertiser is running. Defaults to `false` if not set.

The result will include the unique advertiser ID that can be used to update or remove the advertiser in the future. Here is a sample result:

    {
      "Id":123,
      "Title":"Test advertiser",
      "IsActive":true,
      "IsDeleted":false
    }

## Update Advertiser
***

**PUT http://api.adzerk.net/v1/advertiser/123**

**Parameters**

You should submit the properties below wrapped in a 'advertiser' object. For example, the following could be used to update a advertiser:

    advertiser={
      "Id":123,
      "Title":"Test advertiser",
      "IsDeleted":false,
      "IsActive":true
    }

Properties:

See the properties in the Create section above.

The result will include the unique advertiser ID that can be used to update or remove the advertiser in the future. Here is a sample result:

    {
      "Id":123,
      "Title":"Test advertiser",
      "IsActive":true,
      "IsDeleted":false
    }

## Get Advertiser
***

**GET http://api.adzerk.net/v1/advertiser/123**

**Parameters**

No parameters are needed. As long as the URL has the advertiser Id and it belongs to your network, you'll receive the advertiser object you requested.

The result will include the unique advertiser ID that can be used to update or remove the advertiser in the future. Here is a sample result:

    {
      "Id":123,
      "Title":"Test advertiser",
      "IsActive":true,
      "IsDeleted":false
    }


## Search Advertiser
***

**POST http://api.adzerk.net/v1/advertiser/search**

**Parameters**

You'll need to pass in a single string with a key of "advertiserName". The value should be the term you want to search for. Note that this is a wildcard search.

To search for a single word:

    "advertiserName=Nike"

To search for multiple words, use urlencoding:

    advertiserName=20th%20Century%20Fox

Here is the result of that call in JSON if an advertiser meets the criteria:

    {
        "PageNumber": 1,
        "PageSize": 10,
        "TotalPages": 1,
        "TotalItems": 1,
        "Items": [
            {
                "Id": 12345,
                "Title": "Nike",
                "IsActive": true,
                "IsDeleted": false,   
            }
        ]
    }

If no advertiser is found, the result will contain an empty `Items` object: 

    {
        "PageNumber": 1,
        "PageSize": 10,
        "TotalPages": 0,
        "TotalItems": 0,
        "Items": []
    }

Example curl request: `curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' http://api.adzerk.net/v1/advertiser/search -d "advertiserName=Test”`