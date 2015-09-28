You'll want to use these endpoints if you need to map a flight to a creative.

# Creative Flight Map

## List Creatives
***

**GET http://api.adzerk.net/v1/flight/1234/creatives**

Here is the result of that call in JSON:

    {
      "TotalPages":1,
      "Items":[{
        "Id":12345,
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
          "ImageName":"longstring.jpg",
          "IsHTMLJS":true,
          "ScriptBody":"<html></html>",
          "ImageLink":"http://yourcdn.com/longstring.jpg"
        },
        "CustomTargeting": "$keywords contains \"lorelai\"",
        "DistributionType":1,
        "IsActive":true,
        "ZoneId":0,
        "FlightId":1234,
        "ActiveKeywords":[],
        "IsGoalOverride": true,
        "GoalType": 1,
        "Impressions": 200000,
        "IsStartEndDateOverride": true,
        "StartDate": "/Date(1430481600000)/",
        "EndDate": "/Date(1430827200000)/"
      }]
    }

## Create Creative Flight Map
***

**POST http://api.adzerk.net/v1/flight/1234/creative**

**Parameters**

You should post the properties below wrapped in a 'creative' object. For example, the following could be used to create a new creative:

    creative={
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
        "ImageName":"longstring.jpg",
        "ImageLink":"http://yourcdn.com/longstring.jpg"
      },
      "CustomTargeting":"$keywords contains \"rory\"",
      "DistributionType":1,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "ActiveKeywords":[],
      "GoalType": 1,
      "Goal": 200000,
      "StartDate": "6/1/2015",
      "EndDate": "6/30/2015"
    }

### Using an Existing Creative

Alternatively, you can pass in just a single Id for the Creative object if you've already created one using [[Creative Endpoints]]. An example is provided below:

    creative={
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
      "CustomTargeting":"$keywords contains \"dean\"",
      "DistributionType":1,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "ActiveKeywords":[],
      "GoalType": 1,
      "Goal": 200000,
      "StartDate": "6/1/2015",
      "EndDate": "6/30/2015"
    }

Properties:

**ActiveKeywords** - array of strings (optional) - Keyword targeting for this ad. Note that keyword targeting can also be accomplished via the **CustomTargeting** property. When both methods are used for keyword targeting they both must match&mdash;either one failing to match will prevent the ad from being served.

**CampaignId** - integer - The id found using [[Campaign Endpoints]].

**Creative** - [[Creative Endpoints]] object - One creative object should be passed in to link the flight to the creative.

**CustomTargeting** - string (optional) - a Zerkel query for custom targeting. See [the Adzerk docs](http://help.adzerk.com/hc/en-us/articles/203194385-Zerkel-Queries) for more information on Zerkel queries.

**DistributionType** - integer - Determine how the creative is distributed.  1 = Auto-Balanced, 2 = Percentage, 3 = Fixed number of Impressions (only works with impression goal flights)

**FlightId** - integer - The id found using the [[Flight Endpoints]].

**Iframe** - boolean - True or false value that should indicate whether the Creative should use an iframe.

**Impressions** - integer - The number of impressions that you want this create to run at.

**IsActive** - boolean - True or false value that should indicate whether the ad should serve.

**IsDeleted** - boolean - True or false value that should indicate whether the Creative should be deleted.

**Percentage** - integer - The percentage that you want the campaign to run.

**PublisherAccountId** - integer - The id found using [[Publisher Endpoints]].

**SiteId** - integer (optional) - The ID of a site in your network. This is for creative site targeting. It should only be used when you're sure that this flight/creative map needs to be targeted to an individual site. You can create it in the [[Site Endpoints]].

**SizeOverride** - boolean - True or false value used to determine if the size needs to be overridden. Default is false.

**ZoneId** - integer (optional) - The ID of a zone in your network. This is for creative zone targeting. It should only be used when you're sure that this flight/creative map needs to be targeted to an individual zone. You can create it in the [[Zone Endpoints]].

**GoalType** - integer (optional) - This is an enum value that indicates which goal you wish to use for this ad. Key follows:

    1 = Impressions
    2 = Percentage
    3 = Click
    7 = Any Conversions

**Goal** - integer - The goal number of "things" corresponding to the goal type. For example, if GoalType is 2 (Percentage), then a Goal of 100 represents a 100% goal. If GoalType is 1 (Impressions), then a Goal of 200000 represents a goal of 200,000 impressions. *(Note: when you GET a creative, you will see a value of "null" for Goal, and the goal should be represented as e.g. "Impressions": 200000 or "Percentage": 100. Our API does this conversion behind the scenes.)*

> Note about IsGoalOverride: You will see this field in the results of a GET request for a creative flight map -- this indicates whether or not the flight-level goal is being overridden by an ad-level goal. When creating or updating a creative flight map, however, you do not need to explicitly set IsGoalOverride -- it is set automatically based on whether or not you are supplying GoalType and Goal.

**StartDate** - date (optional) - The start date for this ad.

**EndDate** - date (optional) - The end date for this ad.

> Note about IsStartEndDateOverride: You will see this field in the results of a GET request for a creative flight map -- this indicates whether or not the ad has its own start/end dates. When creating or updating a creative flight map, however, you do not need to explicitly set IsStartEndDateOverride -- it is set automatically based on whether or not you are supplying StartDate and EndDate. 

The result will include the unique creative ID that can be used to update or remove the creative in the future. Here is a sample result:

    {
      "Id":12345,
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
        "ImageName":"longstring.jpg",
        "ImageLink":"http://yourcdn.com/longstring.jpg"
      },
      "CustomTargeting":"$keywords contains \"dean\"",
      "DistributionType":1,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "ActiveKeywords":[],
      "IsGoalOverride": true,
      "GoalType": 1,
      "Impressions": 200000,
      "IsStartEndDateOverride": true,
      "StartDate": "/Date(1430481600000)/",
      "EndDate": "/Date(1430827200000)/"
    }

## Update Creative
***

**PUT http://api.adzerk.net/v1/flight/1234/creative/12345**

**Parameters**

You should submit the properties below wrapped in a 'creative' object. For example, the following could be used to update a creative:

    creative={
      "Id":12345,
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
        "ImageLink":"http://yourcdn.com/longstring.jpg"
      },
      "CustomTargeting":"$keywords contains \"max\"",
      "DistributionType":1,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "ActiveKeywords":[],
      "GoalType": 1,
      "Goal": 200000,
      "StartDate": "6/1/2015",
      "EndDate": "6/30/2015"
    }
   
Alternatively, you can pass in just a single Id for the Creative object if you've already created one using [[Creative Endpoints]]. An example is provided below:

    creative={
      "Id":12345,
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
      "CustomTargeting":"$keywords contains \"luke\"",
      "DistributionType":1,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "ActiveKeywords":[],
      "GoalType": 1,
      "Goal": 200000,
      "StartDate": "6/1/2015",
      "EndDate": "6/30/2015"
    }

    
Properties:

See the properties in the Create section above.

The result will include the unique creative ID that can be used to update or remove the creative in the future. Here is a sample result:

    {
      "Id":12345,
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
        "ImageLink":"http://yourcdn.com/longstring.jpg"
      },
      "CustomTargeting":"$keywords contains \"luke\"",
      "DistributionType":1,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "ActiveKeywords":[],
      "IsGoalOverride": true,
      "GoalType": 1,
      "Impressions": 200000,
      "IsStartEndDateOverride": true,
      "StartDate": "/Date(1430481600000)/",
      "EndDate": "/Date(1430827200000)/"
    }

**CAUTION: Any fields you do not include in a PUT request will be given the default values null, false, 0, or empty array, depending on the field. This will overwrite any existing values. When making a PUT request, make sure you are supplying all of the fields that should have values.**

## Get Flight-Creative Map
***

**GET http://api.adzerk.net/v1/flight/1234/creative/12345**

**Parameters**

No parameters are needed. The Flight-Creative Map Id is required in the URL, not the Creative Id.  The result will include the Flight Id, Creative Id, and Flight-Creative Map Id.  Here is a sample result:

    {
      "Id":12345,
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
        "Id":123456,
        "IsDeleted":false,
        "AdTypeId":1,
        "Alt":"test",
        "IsActive":true,
        "ImageName":"longstring.jpg"
        "ImageLink":"http://yourcdn.com/longstring.jpg"
      },
      "CustomTargeting":"$keywords contains \"sookie\"",
      "DistributionType":1,
      "IsActive":true,
      "ZoneId":0,
      "FlightId":1234,
      "ActiveKeywords":[],
      "IsGoalOverride": true,
      "GoalType": 1,
      "Impressions": 200000,
      "IsStartEndDateOverride": true,
      "StartDate": "/Date(1430481600000)/",
      "EndDate": "/Date(1430827200000)/"
    }

## Delete Flight-Creative Map
***

**GET http://api.adzerk.net/v1/flight/1234/creative/12345/delete**

**Parameters**

No parameters are needed. As long as the URL has the Category Id and it belongs to your network, you'll receive a "Successfully Deleted" message.

## Get Ad Tracking Pixel
***

**GET http://api.adzerk.net/v1/flight/1234/creative/12345/trackingPixel**

**Parameters**

No parameters are needed. The Flight id and Flight Creative Map id are required in the url.

**Result**

Returns an object containing the Flight Creative Map id, the static click url, and the impression pixel url.

```
{   
  "Id":12345,
  "StaticClickUrl":"http://engine.adzerk.net/r?e=eyJhdiI6MzkxLCJhdCI6NCwiY20iOjgyMCwiY2giOjExMjcsImNyIjoyMzEwLCJkbSI6NCwiZmMiOjE5OTksImZsIjoyMzUwLCJudyI6MjMsInBjIjoxMDAsInByIjo3NTYsInJ0IjowLCJzdCI6MCwidXIiOiJlbmNvc2lhLmNvbSIsInJlIjoxfQ&s=YMA6pTLxVb1s4fTtUCdkQQIGyMQ",
  "ImpressionPixelUrl":"http://engine.adzerk.net/p/eyJhdiI6Njk3MTUsImF0Ijo0LCJidCI6MCwiY20iOjI3MzY2NiwiY2giOjM1NDcsImNrIjp7fSwiY3IiOjk0ODMxMSwiZG0iOjQsImZjIjo5OTczODgsImZsIjo2NzczOTQsImlwIjoiNTQuMjI3LjI2LjQxIiwibnciOjE2MzYsInBjIjoxMDAwLCJwciI6NzM4NzIsInJ0IjoyLCJzdCI6MCwiYmYiOnRydWUsInBuIjoiYXprcHJldmlldyIsInJlIjoxfQ/i.gif"
}
```
