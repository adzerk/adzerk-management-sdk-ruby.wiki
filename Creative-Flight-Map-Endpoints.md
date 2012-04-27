You'll want to use these endpoints if you need to map a flight to a creative.

# Creative Flight Map

## List Creatives
***

**GET http://api.adzerk.net/v1/flight/1234/creative**

Here is the result of that call in JSON:

    {
      "TotalPages":1,
      "Items":[{
        "Id":12345,
        "AdFormatId":0,
        "SizeOverride":false,
        "CampaignId":123,
        "MapId":123,
        "PublisherAccountId":123,
        "IsDeleted":false,
        "Percentage":0,
        "Iframe":false,
        "Creative":{
          "AdvertiserId":123,
          "Body":"Test",
          "SiteId":123,
          "Url":"http://adzerk.com",
          "Title":"Test creative",
          "IsSync":false,
          "Id":12345,
          "IsDeleted":false,
          "AdTypeId":1,
          "Alt":"test",
          "IsActive":true,
          "ImageName":"longstring.jpg"
        },
        "DistributionType":0,
        "IsActive":true,
        "ZoneId":0,
        "FlightId":1234,
        "Impressions":100000
      }]
    }

## Create Creative
***

**POST http://api.adzerk.net/v1/flight/1234/creative**

**Parameters**

You should post the properties below wrapped in a 'creative' object. For example, the following could be used to create a new creative:

    "creative":{
      "AdFormatId":0,
      "SizeOverride":false,
      "CampaignId":123,
      "MapId":123,
      "PublisherAccountId":123,
      "IsDeleted":false,
      "Percentage":0,
      "Iframe":false,
      "Creative":{
        "AdvertiserId":123,
        "Body":"Test",
        "SiteId":123,
        "Url":"http://adzerk.com",
        "Title":"Test creative",
        "IsSync":false,
        "Id":12345,
        "IsDeleted":false,
        "AdTypeId":1,
        "Alt":"test",
        "IsActive":true,
        "ImageName":"longstring.jpg"
      },
      "DistributionType":0,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "Impressions":100000
    }

Alternatively, you can pass in just a single Id for the Creative object if you've already created one using [[Creative Endpoints]]. An example is provided below:

    "creative":{
      "AdFormatId":0,
      "SizeOverride":false,
      "CampaignId":123,
      "MapId":123,
      "PublisherAccountId":123,
      "IsDeleted":false,
      "Percentage":0,
      "Iframe":false,
      "Creative":{
        "Id":12345
      },
      "DistributionType":0,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "Impressions":100000
    }


Properties:

**AdFormatId** - integer (optional) - Set this to '1' if the creative is an html or javascript creative.

**SizeOverride** - boolean - True or false value used to determine if the size needs to be overridden. Default is false.

**CampaignId** - integer - The id found using [[Campaign Endpoints]].

**PublisherAccountId** - integer - The id found using [[Publisher Endpoints]].

**IsDeleted** - boolean - True or false value that should indicate whether the Creative should be deleted.

**Percentage** - integer - The percentage that you want the campaign to run.

**Iframe** - boolean - True or false value that should indicate whether the Creative should use an iframe.

**Creative** - [[Creative Endpoints]] object - One creative object should be passed in to link the flight to the creative.

**IsActive** - boolean - True or false value that should indicate whether the ad should serve.

**FlightId** - integer - The id found using the [[Flight Endpoints]].

**Impressions** - integer - The number of impressions that you want this create to run at.

**SiteId** - integer (optional) - The ID of a site in your network. This is for creative site targeting. It should only be used when you're sure that this flight/creative map needs to be targeted to an individual site. You can create it in the [[Site Endpoints]].

**ZoneId** - integer (optional) - The ID of a zone in your network. This is for creative zone targeting. It should only be used when you're sure that this flight/creative map needs to be targeted to an individual zone. You can create it in the [[Zone Endpoints]].

The result will include the unique creative ID that can be used to update or remove the creative in the future. Here is a sample result:

    {
      "Id":12345,
      "AdFormatId":0,
      "SizeOverride":false,
      "CampaignId":123,
      "MapId":123,
      "PublisherAccountId":123,
      "IsDeleted":false,
      "Percentage":0,
      "Iframe":false,
      "Creative":{
        "AdvertiserId":123,
        "Body":"Test",
        "SiteId":123,
        "Url":"http://adzerk.com",
        "Title":"Test creative",
        "IsSync":false,
        "Id":12345,
        "IsDeleted":false,
        "AdTypeId":1,
        "Alt":"test",
        "IsActive":true,
        "ImageName":"longstring.jpg"
      },
      "DistributionType":0,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "Impressions":100000
    }

## Update Creative
***

**PUT http://api.adzerk.net/v1/flight/1234/creative/12345**

**Parameters**

You should submit the properties below wrapped in a 'creative' object. For example, the following could be used to update a creative:

    "creative":{
      "Id":12345,
      "AdFormatId":0,
      "SizeOverride":false,
      "CampaignId":123,
      "MapId":123,
      "PublisherAccountId":123,
      "IsDeleted":false,
      "Percentage":0,
      "Iframe":false,
      "Creative":{
        "AdvertiserId":123,
        "Body":"Test",
        "SiteId":123,
        "Url":"http://adzerk.com",
        "Title":"Test creative",
        "IsSync":false,
        "Id":12345,
        "IsDeleted":false,
        "AdTypeId":1,
        "Alt":"test",
        "IsActive":true,
        "ImageName":"longstring.jpg"
      },
      "DistributionType":0,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "Impressions":100000
    }
   
Alternatively, you can pass in just a single Id for the Creative object if you've already created one using [[Creative Endpoints]]. An example is provided below:

    "creative":{
      "Id":12345,
      "AdFormatId":0,
      "SizeOverride":false,
      "CampaignId":123,
      "MapId":123,
      "PublisherAccountId":123,
      "IsDeleted":false,
      "Percentage":0,
      "Iframe":false,
      "Creative":{
        "Id":12345
      },
      "DistributionType":0,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "Impressions":100000
    }

    
Properties:

See the properties in the Create section above.

The result will include the unique creative ID that can be used to update or remove the creative in the future. Here is a sample result:

    {
      "Id":12345,
      "AdFormatId":0,
      "SizeOverride":false,
      "CampaignId":123,
      "MapId":123,
      "PublisherAccountId":123,
      "IsDeleted":false,
      "Percentage":0,
      "Iframe":false,
      "Creative":{
        "AdvertiserId":123,
        "Body":"Test",
        "SiteId":123,
        "Url":"http://adzerk.com",
        "Title":"Test creative",
        "IsSync":false,
        "Id":12345,
        "IsDeleted":false,
        "AdTypeId":1,
        "Alt":"test",
        "IsActive":true,
        "ImageName":"longstring.jpg"
      },
      "DistributionType":0,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "Impressions":100000
    }

## Get Creative
***

**GET http://api.adzerk.net/v1/flight/1234/creative/12345**

**Parameters**

No parameters are needed. As long as the URL has the creative Id and it belongs to your network, you'll receive the creative object you requested.

The result will include the unique creative ID that can be used to update or remove the site in the future. Here is a sample result:

    {
      "Id":12345,
      "AdFormatId":0,
      "SizeOverride":false,
      "CampaignId":123,
      "MapId":123,
      "PublisherAccountId":123,
      "IsDeleted":false,
      "Percentage":0,
      "Iframe":false,
      "Creative":{
        "AdvertiserId":123,
        "Body":"Test",
        "SiteId":123,
        "Url":"http://adzerk.com",
        "Title":"Test creative",
        "IsSync":false,
        "Id":12345,
        "IsDeleted":false,
        "AdTypeId":1,
        "Alt":"test",
        "IsActive":true,
        "ImageName":"longstring.jpg"
      },
      "DistributionType":0,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "Impressions":100000
    }