#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#creative-flight-map) for the new page.     

##Deprecated instructions

Creative flight maps link creatives to a specific flight, which enables them to serve. Once these are linked, the mapped objects are called **ads**.

List Ads
***

This lists all the ads for a given flight.

**GET https://api.adzerk.net/v1/flight/1234/creatives**

### Response

Here is the result of that call in JSON. Note that depending on the settings of the ad, not all of these properties will be present (such as `IsGoalOverride`):

```
{
    "page": 1,
    "pageSize": 10,
    "totalPages": 1,
    "totalItems": 1,
    "items": [
        {
            "Id": 123456,
            "CampaignId": 123456,
            "FlightId": 123456,
            "ZoneId": null,
            "SiteId": null,
            "PublisherAccountId": 0,
            "Impressions": 100,
            "Percentage": 0,
            "DistributionType": 1,
            "IsDeleted": false,
            "IsActive": true,
            "Creative": {
                "Id": 1234567,
                "Title": "This is My Name",
                "ImageName": "",
                "Url": "https://www.thisismyurl.com",
                "Body": "",
                "AdvertiserId": 12345,
                "IsActive": true,
                "AdTypeId": 5,
                "Alt": "aren't I special",
                "IsDeleted": false,
                "IsSync": false,
                "IsHTMLJS": true,
                "ScriptBody": "JS or HTML content",
                "Metadata": "{\"something\":true}",
                "ImageLink": "httpss://static.adzerk.net/Advertisers/",
                "IsNoTrack":true,
                "IsNetworkAd":false
            },
            "CustomTargeting": "\"something\" = true",
            "FreqCap": 0,
            "FreqCapDuration": 0,
            "FreqCapType": 0,
            "DontAffectParentFreqCap": true,
            "StartDate": "2015-10-01T00:00:00",
            "EndDate": "2015-10-22T00:00:00",
            "StartDateISO": "2015-10-01T00:00:00.0000000",
            "EndDateISO": "2015-10-22T00:00:00.0000000",
            "GoalType": 2,
            "IsGoalOverride": true,
            "IsStartEndDateOverride": true,
            "ActiveKeywords": [
                "keyword1",
                "keyword2"
            ]
        }
    ]
}
```

### Adding Pagination

You can paginate the list of creatives for a given flight. This is especially useful if a flight has more than several hundred creatives.

To paginate the creatives, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/flight/12345/creatives?pageSize=50```

This returns the second page of 25 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" 'https://api.adzerk.net/v1/flight/12345/creatives?pageSize=25&page=2'```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the ads in the flight.

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" api.adzerk.net/v1/flight/12345/creatives`


## Create Ad
***

**POST https://api.adzerk.net/v1/flight/1234/creative**

This creates an ad, linking a creative to a flight. Use the flightId in the URL to create the ad.

### Parameters

You should post the properties below wrapped in a 'creative' object. For example, the following could be used to create a new ad:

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
        "Url":"https://adzerk.com",
        "Title":"Test creative",
        "IsSync":false,
        "Id":12345,
        "IsDeleted":false,
        "AdTypeId":1,
        "Alt":"test",
        "IsActive":true,
        "ImageName":"longstring.jpg",
        "ImageLink":"https://yourcdn.com/longstring.jpg"
        "IsNoTrack":true,
        "IsNetworkAd":false
      },
      "CustomTargeting":"$keywords contains \"rory\"",
      "DistributionType":1,
      "IsActive":true,
      "ZoneId":null,
      "FlightId":1234,
      "ActiveKeywords":[],
      "FreqCap": 0,
      "FreqCapDuration": 0,
      "FreqCapType": 0,
      "GoalType": 1,
      "Goal": 200000,
      "StartDate": "6/1/2015",
      "EndDate": "6/30/2015",
      "StartDateISO": "2015-06-01T00:00:00.0000000",
      "EndDateISO": "2015-06-30T00:00:00.0000000"
    }

### Using an Existing Creative

Alternatively, you can pass in just a single Id for the Creative object if you've already created one using [[Creative Endpoints]]. An example is provided below:

    creative={
      "SizeOverride":false,
      "CampaignId":123,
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
      "ZoneId":null,
      "FlightId":1234,
      "ActiveKeywords":[],
      "FreqCap": 0,
      "FreqCapDuration": 0,
      "FreqCapType": 0,
      "GoalType": 1,
      "Goal": 200000,
      "StartDate": "6/1/2015",
      "EndDate": "6/30/2015",
      "StartDateISO": "2015-06-01T00:00:00.0000000",
      "EndDateISO": "2015-06-30T00:00:00.0000000"
    }

### Properties

**ActiveKeywords** - array of strings (optional) - Keyword targeting for this ad. Note that keyword targeting can also be accomplished via the **CustomTargeting** property. When both methods are used for keyword targeting they both must match&mdash;either one failing to match will prevent the ad from being served.

**CampaignId** - integer - The id found using [[Campaign Endpoints]]. **Required**

**Creative** - [[Creative Endpoints]] object - One creative object should be passed in to link the flight to the creative. **Required**

**CustomTargeting** - string (optional) - a Zerkel query for custom targeting. See [the Adzerk docs](https://help.adzerk.com/hc/en-us/articles/203194385-Zerkel-Queries) for more information on Zerkel queries.

**DistributionType** - integer - Determine how the creative is distributed.  1 = Auto-Balanced, 2 = Percentage, 3 = Fixed number of Impressions (only works with impression goal flights)

**FlightId** - integer - The id found using the [[Flight Endpoints]]. **Required**

**Iframe** - boolean - True or false value that should indicate whether the Creative should use an iframe.

**Impressions** - integer - The number of impressions that you want this creative to run at.

**IsActive** - boolean - True or false value that should indicate whether the ad should serve.

**IsDeleted** - boolean - True or false value that should indicate whether the creative should be deleted.

**IsNetworkAd** - boolean - BETA - Indicates that an ad originating from a third-party (i.e. it uses third-party ad tags) for use with the Click Bucketing feature. Ads with `IsNetworkAd` set to true will have multiple clicks from the same IP address counted as Unique Clicks.

**IsNoTrack** - boolean - BETA - Indicates that an ad originating from a third-party (i.e. it uses third-party ad tags) is EFF Do Not Track compliant. Can only be used if DNT is enabled for your account.

**Percentage** - integer - The percentage that you want the ad to run.

**PublisherAccountId** - integer - The id found using [[Publisher Endpoints]].

**SiteId** - integer (optional) - The ID of a site in your network. This is for creative site targeting. It should only be used when you're sure that this flight/creative map needs to be targeted to an individual site. You can create it in the [[Site Endpoints]].

**SizeOverride** - boolean - True or false value used to determine if the size needs to be overridden. Default is false.

**ZoneId** - integer (optional) - The ID of a zone in your network. This is for creative zone targeting. It should only be used when you're sure that this flight/creative map needs to be targeted to an individual zone. You can create it in the [[Zone Endpoints]].

**GoalType** - integer (optional) - This is an enum value that indicates which goal you wish to use for this ad. Key follows:

    1 = Impressions
    2 = Percentage
    3 = Click
    7 = Any Conversions
    8 = Lifetime Revenue (integer)
    9 = Daily Revenue (integer)

**Goal** - integer - The goal number of "things" corresponding to the goal type. For example, if GoalType is 2 (Percentage), then a Goal of 100 represents a 100% goal. If GoalType is 1 (Impressions), then a Goal of 200000 represents a goal of 200,000 impressions. *(Note: when you GET a creative, you will see a value of "null" for Goal, and the goal should be represented as e.g. "Impressions": 200000 or "Percentage": 100. Our API does this conversion behind the scenes.)*

> Note about IsGoalOverride: You will see this field in the results of a GET request for a creative flight map -- this indicates whether or not the flight-level goal is being overridden by an ad-level goal. When creating or updating a creative flight map, however, you do not need to explicitly set IsGoalOverride -- it is set automatically based on whether or not you are supplying GoalType and Goal.

**FreqCap** - integer (optional) - BETA - the cap of the frequency cap, if you are using ad-level frequency caps

**FreqCapDuration** - integer (optional) - BETA - how long the frequency cap should apply

**FreqCapType** - integer (optional) - BETA - the unit for the frequency cap:

    1 = Hour
    2 = Day

**DontAffectParentFreqCap** - boolean (optional) - Sets whether the ad can "opt-out" of frequency cap settings imposed on it by an advertiser, campaign, or flight frequency cap.

**StartDate** - string (optional) - The start date for this ad.

**EndDate** - string (optional) - The end date for this ad.

**StartDateISO** - string (optional) - The start date for this ad in ISO 8601 format.

**EndDateISO** - string (optional) - The end date for this ad in ISO 8601 format.

> Note about IsStartEndDateOverride: You will see this field in the results of a GET request for a creative flight map -- this indicates whether or not the ad has its own start/end dates. When creating or updating a creative flight map, however, you do not need to explicitly set IsStartEndDateOverride -- it is set automatically based on whether or not you are supplying StartDate and EndDate. 

### Response

The result will include the unique creative ID that can be used to update or remove the creative in the future. Here is a sample result:

    {
      "Id":12345,
      "CampaignId":123,
      "PublisherAccountId":123,
      "IsDeleted":false,
      "Percentage":0,
      "Iframe":false,
      "Creative":{
        "AdvertiserId":123,
        "Body":"Test",
        "SiteId":123,
        "Url":"https://adzerk.com",
        "Title":"Test creative",
        "IsSync":false,
        "Id":12345,
        "IsDeleted":false,
        "AdTypeId":1,
        "Alt":"test",
        "IsActive":true,
        "ImageName":"longstring.jpg",
        "ImageLink":"https://yourcdn.com/longstring.jpg",
        "IsNoTrack":true,
        "IsNetworkAd":false
      },
      "CustomTargeting":"$keywords contains \"dean\"",
      "DistributionType":1,
      "IsActive":true,
      "ZoneId":null,
      "FlightId":1234,
      "ActiveKeywords":[],
      "IsGoalOverride": true,
      "GoalType": 1,
      "Impressions": 200000,
      "IsStartEndDateOverride": true,
      "StartDate": "/Date(1430481600000)/",
      "EndDate": "/Date(1430827200000)/",
      "StartDateISO": "2015-05-01T12:00:00.0000000",
      "EndDateISO": "2015-05-05T12:00:00.0000000"
    }

### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/flight/12345/creative -d 'creative={"CampaignId":12345,"Creative":{"AdvertiserId":1234,"Body":"test","Url":"https://adzerk.com","Title":"my name","AdTypeId":5,"IsHTMLJS":true,"ScriptBody":"this"},"FlightId":12345,"GoalType":1, "Goal":100}'`


## Update Ad
***

**PUT https://api.adzerk.net/v1/flight/1234/creative/12345**

This updates the ad with new properties.

### Parameters

You should submit the properties below wrapped in a 'creative' object. For example, the following could be used to update a creative:

    creative={
      "Id":12345,
      "SizeOverride":false,
      "CampaignId":123,
      "PublisherAccountId":123,
      "IsDeleted":false,
      "Percentage":0,
      "Iframe":false,
      "Creative":{
        "AdvertiserId":123,
        "Body":"Test",
        "SiteId":123,
        "Url":"https://adzerk.com",
        "Title":"Test creative",
        "IsSync":false,
        "Id":12345,
        "IsDeleted":false,
        "AdTypeId":1,
        "Alt":"test",
        "IsActive":true,
        "ImageName":"longstring.jpg"
        "ImageLink":"https://yourcdn.com/longstring.jpg",
        "IsNoTrack":true,
        "IsNetworkAd":false
      },
      "CustomTargeting":"$keywords contains \"max\"",
      "DistributionType":1,
      "IsActive":true,
      "ZoneId":null,
      "FlightId":1234,
      "ActiveKeywords":[],
      "GoalType": 1,
      "Goal": 200000,
      "StartDate": "6/1/2015",
      "EndDate": "6/30/2015",
      "StartDateISO": "2015-06-01T12:00:00.0000000",
      "EndDateISO": "2015-06-30T12:00:00.0000000"
    }
   
Alternatively, you can pass in just a single Id for the Creative object if you've already created one using [[Creative Endpoints]]. An example is provided below:

    creative={
      "Id":12345,
      "SizeOverride":false,
      "CampaignId":123,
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
      "ZoneId":null,
      "FlightId":1234,
      "ActiveKeywords":[],
      "GoalType": 1,
      "Goal": 200000,
      "StartDate": "6/1/2015",
      "EndDate": "6/30/2015",
      "StartDateISO": "2015-06-01T12:00:00.0000000",
      "EndDateISO": "2015-06-30T12:00:00.0000000"
    }

    
### Properties

See the properties in the Create section above.

### Response

The result will include the unique creative ID that can be used to update or remove the creative in the future. Here is a sample result:

        {  
        "Id":12345,
        "CampaignId":1234,
        "FlightId":1234,
        "ZoneId":null,
        "SiteId":null,
        "Iframe":null,
        "PublisherAccountId":0,
        "Impressions":200000,
        "Percentage":0,
        "DistributionType":null,
        "IsDeleted":false,
        "IsActive":true,
        "Creative":{  
            "Id":123456,
            "Title":"Test creative",
            "ImageName":"",
            "Url":"https://adzerk.com",
            "Body":"Test",
            "AdvertiserId":1234,
            "IsActive":true,
            "AdTypeId":5,
            "Alt":"test",
            "IsDeleted":false,
            "IsSync":false,
            "IsHTMLJS":true,
            "ScriptBody":"Flight Creative Map",
            "Metadata":null,
            "ImageLink":"httpss://static.adzerk.net/Advertisers/",
            "IsNoTrack":true,
            "IsNetworkAd":false
        },
        "CustomTargeting":"$keywords contains \"max\"",
        "FreqCap":null,
        "FreqCapDuration":null,
        "FreqCapType":null,
        "StartDate":"\/Date(1433116800000)\/",
        "EndDate":"\/Date(1451433600000)\/",
        "GoalType":1,
        "Goal":null,
        "IsGoalOverride":true,
        "IsStartEndDateOverride":true,
        "ActiveKeywords":[  

        ],
        "RtbCustomFields":null
    }

  

**CAUTION: Any fields you do not include in a PUT request will be given the default values null, false, 0, or empty array, depending on the field. This will overwrite any existing values. When making a PUT request, make sure you are supplying all of the fields that should have values.**

### curl

`curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/flight/1234/creative/123456 -d 'creative={"Id":123456, "SizeOverride":false, "CampaignId":12345, "IsDeleted":false, "Iframe":false, "Creative":{"Id":123456}, "DistributionType":1, "IsActive":true, "FlightId":1234, "ActiveKeywords":[], "GoalType": 1, "Goal": 200000, "StartDate": "6/1/2015", "EndDate": "12/30/2015"}'`

## Get Ad
***

**GET https://api.adzerk.net/v1/flight/1234/creative/12345**

### Parameters

No parameters are needed. The Flight-Creative Map Id (Ad Id) is required in the URL, not the Creative Id.  The result will include the Flight Id, Creative Id, and Flight-Creative Map Id.  

### Response

Here is a sample result:

    {  
        "Id":1227159,
        "CampaignId":258367,
        "FlightId":616145,
        "ZoneId":null,
        "SiteId":null,
        "Iframe":null,
        "PublisherAccountId":0,
        "Impressions":100,
        "Percentage":0,
        "DistributionType":null,
        "IsDeleted":false,
        "IsActive":false,
        "Creative":{  
            "Id":1163487,
            "Title":"my name",
            "ImageName":"",
            "Url":"https://adzerk.com",
            "Body":"duh",
            "AdvertiserId":84825,
            "IsActive":null,
            "AdTypeId":5,
            "Alt":null,
            "IsDeleted":null,
            "IsSync":null,
            "IsHTMLJS":true,
            "ScriptBody":"this",
            "Metadata":null,
            "ImageLink":"httpss://static.adzerk.net/Advertisers/",
            "IsNoTrack":true,
            "IsNetworkAd":false
        },
        "CustomTargeting":"$keywords contains \"sookie\"",
        "FreqCap":null,
        "FreqCapDuration":null,
        "FreqCapType":null,
        "StartDate":null,
        "EndDate":null,
        "GoalType":1,
        "Goal":null,
        "IsGoalOverride":true,
        "GoalType": 1,
        "Impressions": 200000,
        "IsStartEndDateOverride":true,
        "StartDate": "/Date(1430481600000)/",
        "EndDate": "/Date(1430827200000)/"
        "ActiveKeywords":[  

        ],
        "RtbCustomFields":null
    }


### curl   

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>'   https://api.adzerk.net/v1/flight/12345/creative/123456`


## Delete Ad
***

**GET https://api.adzerk.net/v1/flight/1234/creative/12345/delete**

This removes the map between creative and flight, deleting the ad. However, it does remove the creative itself.

### Parameters

No parameters are needed. 

### Response

As long as the URL has the Category Id and it belongs to your network, you'll receive the message:

`"This creative map has been deleted"`

### curl

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>'   https://api.adzerk.net/v1/flight/12345/creative/123456/delete`


## Get Ad Tracking Pixel and ClickUrl
***

**GET https://api.adzerk.net/v1/flight/1234/creative/12345/trackingPixel**

This returns the a `StaticClickUrl` for tracking clicks with the ad, as well as a `ImpressionPixelUrl` for tracking impressions. This is most useful for static text link ads that cannot be served by JavaScript ad code or the Native Ads API.

### Parameters

No parameters are needed. The Flight id and Flight Creative Map id are required in the url.

### Result

Returns an object containing the Flight Creative Map id, the static click url, and the impression pixel url.

```
{   
  "Id":12345,
  "StaticClickUrl":"https://engine.adzerk.net/r?e=eyJhdiI6MzkxLCJhdCI6NCwiY20iOjgyMCwiY2giOjExMjcsImNyIjoyMzEwLCJkbSI6NCwiZmMiOjE5OTksImZsIjoyMzUwLCJudyI6MjMsInBjIjoxMDAsInByIjo3NTYsInJ0IjowLCJzdCI6MCwidXIiOiJlbmNvc2lhLmNvbSIsInJlIjoxfQ&s=YMA6pTLxVb1s4fTtUCdkQQIGyMQ",
  "ImpressionPixelUrl":"https://engine.adzerk.net/p/eyJhdiI6Njk3MTUsImF0Ijo0LCJidCI6MCwiY20iOjI3MzY2NiwiY2giOjM1NDcsImNrIjp7fSwiY3IiOjk0ODMxMSwiZG0iOjQsImZjIjo5OTczODgsImZsIjo2NzczOTQsImlwIjoiNTQuMjI3LjI2LjQxIiwibnciOjE2MzYsInBjIjoxMDAwLCJwciI6NzM4NzIsInJ0IjoyLCJzdCI6MCwiYmYiOnRydWUsInBuIjoiYXprcHJldmlldyIsInJlIjoxfQ/i.gif"
}
```

### curl

` curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>'   https://api.adzerk.net/v1/flight/12345/creative/123456/trackingPixel`

