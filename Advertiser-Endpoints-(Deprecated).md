#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#advertiser) for the new page.     

##Deprecated instructions

## List Advertisers
***

**GET https://api.adzerk.net/v1/advertiser**

This returns a JSON object of all the advertisers in your network. Here is the result of that call in JSON:

    {
      "page": 1,
      "pageSize": 10,
      "totalPages":1,
      "totalItems":1,
      "items":[
        {
            "Id":123,
            "Title":"Test advertiser",
            "IsActive":true
            "IsDeleted":false,
            "PlacementLimit":null,
            "FreqCap": 2,
            "FreqCapDuration": 10,
            "FreqCapType": 1
        }
      ]
    }

### Adding Pagination

You can paginate the list of advertisers. This is especially useful if your network has more than several dozen advertisers.

To paginate the advertisers, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/advertiser?pageSize=50```

This returns the second page of 25 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" 'https://api.adzerk.net/v1/advertiser?pageSize=25&page=2'```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the advertisers in your network.

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/advertiser`



## Create Advertiser
***

**POST https://api.adzerk.net/v1/advertiser**

This creates a new advertiser for your network.

### Parameters

You should post the properties below wrapped in a 'advertiser' object. For example, the following could be used to create a new advertiser:

    advertiser={
      "Title":"Test advertiser",
      "IsDeleted":false,
      "IsActive":true,
      "PlacementLimit":0,
      "FreqCap": 2,
      "FreqCapDuration": 10,
      "FreqCapType": 1
    }

### Properties

**Title** - string - The name used to describe the advertiser. **Required.**

**IsDeleted** - boolean - (optional) - The property that determines if the advertiser is deleted.

**IsActive** - boolean - (optional) - The property that determines if the advertiser is running. Defaults to `false` if not set.

**PlacementLimit** - integer - (optional) - How many placements the advertiser's ads are allowed to fill per request.

**FreqCap** - integer (optional) - The number of times that you would like the frequency cap to occur.

**FreqCapDuration** - integer (optional) - How often the frequency cap should occur.

**FreqCapType** - integer (optional) - This is an enum value to indicate which unit of time you would like frequency capping to occur. Key follows:

    1 = Hour.
    2 = Day.
    
A good way to understand frequency capping is to use the following sentence:

    Display this advertiser {{FreqCap}} times per {{FreqCapDuration}} {{FreqCapType}}.
    
    Or Display this advertiser 3 times per 6 hours.

### Response

The result will include the unique advertiser ID that can be used to update or remove the advertiser in the future. Here is a sample result:

    {
    "Id": 12345,
    "Title": "Test advertiser",
    "IsActive": true,
    "IsDeleted": false,
    "PlacementLimit":0,
    "FreqCap": 2,
    "FreqCapDuration": 10,
    "FreqCapType": 1
    }

### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/advertiser -d 'advertiser={"Title":"Test advertiser","IsDeleted":false,"IsActive":true}'`


## Update Advertiser
***

**PUT https://api.adzerk.net/v1/advertiser/123**

This updates the properties of an advertiser in your network that has already been created.

### Parameters

You should submit the properties below wrapped in a 'advertiser' object. For example, the following could be used to update a advertiser:

    advertiser={
      "Id":123,
      "Title":"Test advertiser",
      "IsDeleted":false,
      "IsActive":true,
      "PlacementLimit":3,
      "FreqCap": 2,
      "FreqCapDuration": 10,
      "FreqCapType": 1
    }

### Properties

See the properties in the Create section above.

### Response

The result will include the unique advertiser ID that can be used to update or remove the advertiser in the future. Here is a sample result:

    {
      "Id":123,
      "Title":"Test advertiser",
      "IsActive":true,
      "IsDeleted":false,
      "PlacementLimit":3,
      "FreqCap": 2,
      "FreqCapDuration": 10,
      "FreqCapType": 1
    }

_**Note:**_ Once you set `IsDeleted` on an advertiser object to `true`, you cannot set it to `false` again. Instead, the API will return:

`{"message":"This advertiser is deleted."}`

### curl:

`curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/advertiser/12345 -d 'advertiser={"Id":12345,"Title":"Test advertiser","IsActive":true}'`


## Get Advertiser
***

**GET https://api.adzerk.net/v1/advertiser/123**

This returns the properties of an advertiser.

### Parameters

No parameters are needed. As long as the URL has the advertiser Id and it belongs to your network, you'll receive the advertiser object you requested.

### Response

The result will include the unique advertiser ID that can be used to update or remove the advertiser in the future. Here is a sample result:

    {
      "Id":123,
      "Title":"Test advertiser",
      "IsActive":true,
      "IsDeleted":false,
      "PlacementLimit":null,
      "FreqCap": 2,
      "FreqCapDuration": 10,
      "FreqCapType": 1
    }

### curl:

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/advertiser/123`

## Search Advertiser
***

**POST https://api.adzerk.net/v1/advertiser/search**

This returns advertiser properties via a search on the advertiser's `Title`.

### Parameters

You'll need to pass in a single string with a key of "advertiserName". The value should be the term you want to search for. Note that this is a wildcard search.

To search for a single word:

    "advertiserName=Nike"

To search for multiple words, use urlencoding:

    advertiserName=20th%20Century%20Fox

### Response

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
                "PlacementLimit":null,
                "FreqCap": 2,
                "FreqCapDuration": 10,
                "FreqCapType": 1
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


### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/advertiser/search -d "advertiserName=Test”`

## Get Conversion Tracking Pixel for an Advertiser
***

**GET https://api.adzerk.net/v1/advertiser/12345/trackingCode**

This returns a conversion tracking pixel wrapped in JavaScript that should be placed on an HTML page to track conversions for the advertiser's campaigns. When a user loads the JavaScript, Adzerk will track a conversion for the creative, flight, campaign, and advertiser that referred the user to the conversion page.

_**Note**_: Conversion tracking must be enabled on a flight for a conversion to be counted.

### Parameters

No parameters are needed. As long as the URL has the advertiser Id and it belongs to your network, you'll receive the tracking pixel object you requested.

### Response

Here is the result of that call in JSON:

    {
	   "trackingCode": "<script type=\"text/javascript\">var it=document.createElement(\"img\");var u=\"https://engine.adzerk.net/e/1234/12345/e.gif\";var t=new Date().getTime();var ut=u+\"?_=\"+t;it.src=ut;it.border=0;</script>"
    }

### curl:

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/advertiser/12345/trackingCode`