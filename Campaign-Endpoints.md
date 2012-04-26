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
        "IsActive":true
      }]
    }

## Create Campaign
***

**POST http://api.adzerk.net/v1/campaign**

**Parameters**

You should post the properties below wrapped in a 'campaign' object. For example, the following could be used to create a new campaign:

    "campaign":{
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
      "IsActive":false
    }

Properties:

**Name** - string - The name used to describe the campaign.

**StartDate** - json date - The start date for the campaign.

**EndDate** - json date (optional) - The end date for the campaign.

**AdvertiserId** - integer - The advertiser id for the campaign.

**IsActive** - boolean - True or false value that should indicate whether the campaign should serve ads.

**IsDeleted** - boolean - True or false value that should indicate whether the campaign should be deleted.

**Price** - float/decimal - The price at which the campaign was purchased.

**Flights** - (optional) - array of flight objects - You can either pass in an array of flights or none at all. The properties for this object can be found in the [[Flight Endpoints]] documentation.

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
      "IsDeleted":false
    }

## Update Campaign
***

**PUT http://api.adzerk.net/v1/campaign/12345**

**Parameters**

You should submit the properties below wrapped in a 'campaign' object. For example, the following could be used to update a campaign:

    "campaign":{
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
      "IsActive":false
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
      "IsDeleted":false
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
      "IsDeleted":false
    }
