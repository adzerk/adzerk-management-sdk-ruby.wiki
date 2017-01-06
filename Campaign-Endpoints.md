#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#campaign) for the new page.     

##Deprecated instructions

List Campaigns
***

**GET https://api.adzerk.net/v1/campaign**

This returns a list of all campaigns in your account.

### Query Parameters

**?isArchived** - boolean (optional) - If true, returns only archived flights. If you do not add the parameter, `isArchived` defaults to false.

### Response

Here is the result of that call in JSON:

    {
        "page": 1,
        "pageSize": 10,
        "totalPages": 5,
        "totalItems": 43,
        "items": [
            {
                "Id": 1234,
                "Name": "Test campaign",
                "StartDate": "2012-06-29T15:41:00",
                "IsActive": true,
                "Price": 0,
                "AdvertiserId": 1234,
                "FreqCap": 2,
                "FreqCapDuration": 10,
                "FreqCapType": 1,
                "DontAffectParentFreqCap": true,
                "CustomFieldsJson": "{\"NUM\":\"100\",\"STR\":\"test\",\"STRREQ\":\"This\"}", 
                "IsDeleted": false,
                "SalespersonId": 1234, 
                "IsArchived": null
            }
        ]
    }

### Adding Pagination

You can paginate the list of campaigns. This is especially useful if your network has more than several dozen campaigns.

To paginate the campaigns, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/campaign?pageSize=50```

This returns the second page of 25 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" 'https://api.adzerk.net/v1/campaign?pageSize=25&page=2'```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the campaigns in your network.

### curl

```
curl -X GET \
     -H "X-Adzerk-ApiKey:<APIKEY>" \
     -H "Content-Type:application/x-www-form-urlencoded" \
     https://api.adzerk.net/v1/campaign
```

```
curl -X GET \
     -H "X-Adzerk-ApiKey:<APIKEY>" \
     -H "Content-Type:application/x-www-form-urlencoded" \
     https://api.adzerk.net/v1/campaign?isArchived=true
```

## Create Campaign
***

**POST https://api.adzerk.net/v1/campaign**

This creates a new campaign in your network. You can include pre-existing flights, or you can pass in a blank array.

### Parameters

You should post the properties below wrapped in a 'campaign' object. For example, the following could be used to create a new campaign:

    campaign={
      "EndDate":"12/31/2011",
      "AdvertiserId":123,
      "Name":"Test",
      "flights":[],
      "IsDeleted":false,
      "StartDate":"1/1/2011",
      "Price":"10.00",
      "IsActive":false,
      "SalespersonId":1234,
      "FreqCap": 2,
      "FreqCapDuration": 10,
      "FreqCapType": 1,
      "DontAffectParentFreqCap": true,
      "CustomFieldsJson": "{\"SKU\":\"ROS Sidebar\"}",
      "IsArchived":false
    }


### Properties

**Name** - string - The name used to describe the campaign. **Required**

**StartDate** - json date - The start date for the campaign. **Required**

**EndDate** - json date (optional) - The end date for the campaign.

**AdvertiserId** - integer - The advertiser id for the campaign. **Required**

**IsActive** - boolean - True or false value that should indicate whether the campaign should serve ads. Defaults to `false` if not set.

**IsDeleted** - boolean - True or false value that should indicate whether the campaign should be deleted.

**Price** - float/decimal - The price at which the campaign was purchased.

**flights** - array of flight objects - You can either pass in an array of flights or a blank array. The properties for this object can be found in the [[Flight Endpoints]] documentation. **Required**

**SalespersonId** - integer (optional) - This is a network-level login Id representing the user that sold the campaign.  Note: this feature is a paid add-on and not available for all users. Contact your account manager for details.

**FreqCap** - integer (optional) - The number of times that you would like the frequency cap to occur.

**FreqCapDuration** - integer (optional) - How often the frequency cap should occur.

**FreqCapType** - integer (optional) - This is an enum value to indicate which unit of time you would like frequency capping to occur. Key follows:

    1 = Hour.
    2 = Day.
    
A good way to understand frequency capping is to use the following sentence:

    Display this campaign {{FreqCap}} times per {{FreqCapDuration}} {{FreqCapType}}.
    
    Or Display this campaign 3 times per 6 hours.

**DontAffectParentFreqCap** - boolean (optional) - Sets whether the campaign can "opt-out" of frequency cap settings imposed on it by an advertiser frequency cap.

**CustomFieldsJson** - string (optional) - if your network is set up for custom fields, you can set them either via the UI or with this field in the API. You must supply a valid, escaped JSON string containing values for each of your custom fields. For example, if the only custom field you have is a drop-down box to select SKU values, and one of the possible SKU values is "ROS Sidebar", you can set the SKU of a flight to "ROS Sidebar" like this:

``"CustomFieldsJson": "{\"SKU\":\"ROS Sidebar\"}"``

**IsArchived** - boolean (optional) - Sets whether the campaign is archived. This prevents it from serving and removes it from the list of campaigns (both in the UI and when you `GET` campaigns for your account).

### Response

The result will include the unique campaign ID that can be used to update or remove the campaign in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"Test",
      "StartDate":"/Date(1293840000000)/",
      "EndDate":null, 
      "IsActive":true,
      "Price":10.00,
      "AdvertiserId":123,
      "Flights":[],
      "IsDeleted":false,
      "SalespersonId":1234,
      "FreqCap": 2,
      "FreqCapDuration": 10,
      "FreqCapType": 1,
      "DontAffectParentFreqCap": true,
      "CustomFieldsJson": "{\"SKU\":\"ROS Sidebar\"}"
      "IsArchived":false
    }


### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/campaign -d 'campaign={"Name":"test","StartDate":"1/1/2011","AdvertiserId":12345,"Price":0.1,"IsActive":true,"flights":[]}'`


## Update Campaign
***

**PUT https://api.adzerk.net/v1/campaign/12345**

Updates a pre-existing campaign with new parameters.

### Parameters

You should submit the properties below wrapped in a 'campaign' object. Name, Id, StartDate, and AdvertiserId are required. For example, the following could be used to update a campaign:

    campaign={
      "Id":1234,
      "EndDate":"12/31/2011",
      "AdvertiserId":123,
      "Name":"Test",
      "IsDeleted":false,
      "StartDate":"1/1/2011",
      "Price":"10.00",
      "IsActive":false,
      "SalespersonId":1234,
      "IsArchived":true
    }

### Properties

See the properties in the Create section above.

### Response

The result will include the unique campaign ID that can be used to update or remove the campaign in the future. Here is a sample result:

    {
        "Id": 123456,
        "Name": "Test",
        "StartDate": "/Date(1420070400000)/",
        "EndDate": null,
        "IsActive": true,
        "Price": 0,
        "AdvertiserId": 84825,
        "Flights": null,
        "IsDeleted": false,
        "SalespersonId": null,
        "CustomFieldsJson": null,
        "IsArchived":true
    }

### curl

`curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/campaign/123456 -d 'campaign={"Name":"Test2","Id":123456,"StartDate":"1/1/2015","AdvertiserId":12345,"IsActive":true}'`


## Get Campaign
***

**GET https://api.adzerk.net/v1/campaign/12345**

This returns parameters for a given campaignId. 

### Parameters

No parameters are needed. As long as the URL has the campaign Id and it belongs to your network, you'll receive the campaign object you requested.

### Query Parameters

**?excludeFlights** - boolean (optional) - If true, the endpoint returns only the campaign metadata without flight objects. This is useful if your campaign contains many flights.

Instead of returning flight objects, the `Flights` parameter will return with a value of `null`.  `excludeFlights` defaults to false.

### Response

The result will include the unique site ID that can be used to update or remove the site in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"Test",
      "StartDate":"/Date(1420070400000)/",
      "EndDate": null,
      "IsActive":false,
      "Price":10.00,
      "AdvertiserId":123,
      "Flights":[],
      "IsDeleted":false,
      "SalespersonId":1234,
      "CustomFieldsJson": null,
      "IsArchived":null
    }

### curl

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/campaign/12345`

## Search Campaigns
***

**POST https://api.adzerk.net/v1/campaign/search**

This returns campaign properties via a search on the campaign's Name.

### Parameters

You'll need to pass in a single named parameter with a key of "campaignName". The value should be the encoded version of the term you want to search for. An example is provided below:

    "campaignName=Test%20Campaign"

### Response

The result will be a JSON list of all campaigns for which the value of campaignName is contained in the name property (aka wildcard search). An example is show below:

    {"PageNumber":1,
    "PageSize":10,
    "TotalPages":1,
    "TotalItems":2,
    "Items":[{
   	    "Id":123,
	    "Name":"Test Campaign",
	    "StartDate":"\/Date(1293858000000-0500)\/",
  	    "EndDate":"\/Date(1325307600000-0500)\/",
	    "IsActive":true,
	    "Price":10.00,
	    "AdvertiserId":1234,
	    "Flights":null,
	    "IsDeleted":false,
            "SalespersonId":1234,
            "IsArchived":null},

	    {"Id":1234,
	    "Name":"Test Campaign Two",
	    "StartDate":"\/Date(1293858000000-0500)\/",
  	    "EndDate":"\/Date(1325307600000-0500)\/",
	    "IsActive":true,
	    "Price":10.00,
	    "AdvertiserId":12345,
	    "Flights":null,
	    "IsDeleted":false,
            "SalespersonId":1234,
            "IsArchived":null
	    }]
    }

### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/campaign/search -d 'campaignName=test'`