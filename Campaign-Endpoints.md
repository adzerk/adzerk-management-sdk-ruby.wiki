# Campaign Endpoints

## List Campaigns
***

**GET http://api.adzerk.net/v1/campaign**

Here is the result of that call in JSON:

    {
      "TotalPages":13,
      "Items":[{
        "EndDate":"/Date(1285473600000-0400)/",
        "AdvertiserId":391,
        "Name":"New Campaign",
        "Id":820,
        "IsDeleted":false,
        "StartDate":"/Date(1282881600000-0400)/",
        "Price":0,
        "IsActive":true,
        "SalespersonId":1234
      }]
    }

## Create Campaign
***

**POST http://api.adzerk.net/v1/campaign**

**Parameters**

You should post the properties below wrapped in a 'campaign' object. For example, the following could be used to create a new campaign:

    campaign={
      "EndDate":"12/31/2011",
      "AdvertiserId":123,
      "Name":"Test",
      "Flights":[{
        "EndDate":"12/31/2011",
        "ChannelId":1234,
        "PriorityId":1234,
        "Keywords":"test, test2",
        "Name":"Test Flight",
        "IsDeleted":false,
        "StartDate":"1/1/2011",
        "Price":"5.00",
        "Impressions":10000,
        "NoEndDate":false
      }],
      "IsDeleted":false,
      "StartDate":"1/1/2011",
      "Price":"10.00",
      "IsActive":false,
      "SalespersonId":1234
      "CustomFieldsJson": "{\"SKU\":\"ROS Sidebar\"}"
    }

Properties:

**Name** - string - The name used to describe the campaign. **Required**

**StartDate** - json date - The start date for the campaign. **Required**

**EndDate** - json date (optional) - The end date for the campaign.

**AdvertiserId** - integer - The advertiser id for the campaign. **Required**

**IsActive** - boolean - True or false value that should indicate whether the campaign should serve ads. Defaults to `false` if not set.

**IsDeleted** - boolean - True or false value that should indicate whether the campaign should be deleted.

**Price** - float/decimal - The price at which the campaign was purchased.

**Flights** - array of flight objects - You can either pass in an array of flights or a blank array. The properties for this object can be found in the [[Flight Endpoints]] documentation. **Required**

**SalespersonId** - integer (optional) - This is a network-level login Id representing the user that sold the campaign.  note: this feature is in beta and not available to all users

**CustomFieldsJson** - string (optional) - if your network is set up for custom fields, you can set them either via the UI or with this field in the API. You must supply a valid, escaped JSON string containing values for each of your custom fields. For example, if the only custom field you have is a drop-down box to select SKU values, and one of the possible SKU values is "ROS Sidebar", you can set the SKU of a flight to "ROS Sidebar" like this:

``"CustomFieldsJson": "{\"SKU\":\"ROS Sidebar\"}"``

The result will include the unique campaign ID that can be used to update or remove the campaign in the future. Here is a sample result:

    {
      "Id":1194,
      "Name":"Test",
      "StartDate":"\/Date(1293858000000-0500)\/",
      "EndDate":"\/Date(1325307600000-0500)\/",
      "IsActive":false,
      "Price":10.00,
      "AdvertiserId":123,
      "Flights":[],
      "IsDeleted":false,
      "SalespersonId":1234
      "CustomFieldsJson": "{\"SKU\":\"ROS Sidebar\"}"
    }

## Update Campaign
***

**PUT http://api.adzerk.net/v1/campaign/12345**

**Parameters**

You should submit the properties below wrapped in a 'campaign' object. For example, the following could be used to update a campaign:

    campaign={
      "Id":1234,
      "EndDate":"12/31/2011",
      "AdvertiserId":123,
      "Name":"Test",
      "Flights":[{
        "EndDate":"12/31/2011",
        "ChannelId":1234,
        "Keywords":"test, test2",
        "Name":"Test Flight",
        "IsDeleted":false,
        "StartDate":"1/1/2011",
        "Price":"5.00",
        "Impressions":10000,
        "NoEndDate":false
      }],
      "IsDeleted":false,
      "StartDate":"1/1/2011",
      "Price":"10.00",
      "IsActive":false,
      "SalespersonId":1234
    }

Properties:

See the properties in the Create section above.

The result will include the unique campaign ID that can be used to update or remove the campaign in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"Test",
      "StartDate":"\/Date(1293858000000-0500)\/",
      "EndDate":"\/Date(1325307600000-0500)\/",
      "IsActive":false,
      "Price":10.00,
      "AdvertiserId":123,
      "Flights":[],
      "IsDeleted":false,
      "SalespersonId":1234
    }

## Get Campaign
***

**GET http://api.adzerk.net/v1/campaign/12345**

**Parameters**

No parameters are needed. As long as the URL has the campaign Id and it belongs to your network, you'll receive the campaign object you requested.

The result will include the unique site ID that can be used to update or remove the site in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"Test",
      "StartDate":"\/Date(1293858000000-0500)\/",
      "EndDate":"\/Date(1325307600000-0500)\/",
      "IsActive":false,
      "Price":10.00,
      "AdvertiserId":123,
      "Flights":[],
      "IsDeleted":false,
      "SalespersonId":1234
    }

## Search Campaigns
***

**POST http://api.adzerk.net/v1/campaign/search**

**Parameters**

You'll need to pass in a single named parameter with a key of "campaignName". The value should be the encoded version of the term you want to search for. An example is provided below:

    "campaignName=Test%20Campaign"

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
            "SalespersonId":1234},

	    {"Id":1234,
	    "Name":"Test Campaign Two",
	    "StartDate":"\/Date(1293858000000-0500)\/",
  	    "EndDate":"\/Date(1325307600000-0500)\/",
	    "IsActive":true,
	    "Price":10.00,
	    "AdvertiserId":12345,
	    "Flights":null,
	    "IsDeleted":false,
            "SalespersonId":1234
	    }]
    }
