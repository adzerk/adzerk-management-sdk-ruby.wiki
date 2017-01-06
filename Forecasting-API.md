#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#forecasting-api) for the new page.     

##Deprecated instructions

Forecasts return a report that shows projected and booked impressions over a future time period. Forecasts are most useful for a sales team booking directly sold impressions.

 Create a queued forecast
***

**POST https://api.adzerk.net/v1/forecast/queue**

This returns a GUID for the forecast. Refer to the [Reporting API](https://github.com/adzerk/adzerk-api/wiki/Reporting-API/) for more details.

###Parameters

You can specify the criteria for the report using an object titled "criteria".

### Properties

**StartDate** - string - The start date for the forecast. Must be in the future. Deprecated in favor of `StartDateISO`.

**EndDate** - string - The end date for the forecast. Must be in the future. Deprecated in favor of `EndDateISO`.

**StartDateISO** - string (optional) - The start date of the forecast in ISO 8601 format. Format:

    YYYY-MM-DDTHH:MM:SS

If a `StartDateISO` contradicts the `StartDate`, the `StartDateISO` will take precedence. Note that time is not implemented in this version of Adzerk forecasting, so your report requests should use midnight GMT, such as:

    2016-06-01T00:00:00

**EndDateISO** - string (optional) - The end date of the forecast in ISO 8601 format. If an `EndDateISO` contradicts the `EndDate`, the `EndDateISO` will take precedence.


**Parameters** - List of Crit objects - An unlimited number of criteria that can be applied to a forecast. The possible terms are advertiserId, campaignId, flightId, creativeId, channelId, adTypeId, siteId, zoneId, countryCode, metroCode, and keyword.

(_Note_: flightId will be returned as OptionId in the report.)

#### Example Parameters
Here is a sample criteria object that will generate a forecast for a specific Channel: 

`criteria={'StartDate': '1/1/2015', 'EndDate': '2/1/2015', 'Parameters': [{'channelId': 1234}]}`

### Result
Returns an object with a single property, Id, which represents the GUID of the queued forecast.

    {
        "Id": "d9cbd104-80f5-428a-825b-af87a472af78"
    }

Note: Report ids will only persist for 30 days from creation.

### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https//api.adzerk.net/v1/forecast/queue -d 'criteria={"StartDate":"11/01/2015","EndDate":"11/30/2015", "Parameters":[{"advertiserId":12345}]}'`

## Poll for the result of a queued forecast
***

**GET https//api.adzerk.net/v1/forecast/queue/{id}**

This returns a finished report from the GUID.

### Parameters
Takes a single parameter in the URL, the GUID of a queued forecast.

### Result
Returns an object with the following properties:

**Id** - string - the GUID supplied in the request

**Status** - int - an enum representing the status of the queued report, with the following values:
    1 = In progress,
    2 = Complete,
    3 = Error

**Message** - string - if Status is Error, this will contain the error message, null otherwise.

**Result** - Forecast object - if Status is Complete, this will contain the requested forecast, null otherwise. An example of the Forecast object is above.

### Example Forecast Result

Note that a forecast will include both Flights (Options) and MediaPlans if the Sales Management add-on is installed in your account.

    {
       "Days":1720,
       "PastImpressions":0,
       "PastImpressions2x":0,
       "CurrentGrowthPct":0.0,
       "ProjectedImpressions":1720,
       "AvailableImpressions":-2381188,
       "Options":[
          {
             "Id":0,
             "StartDate":"2015-06-25T18:10:00",
             "Name":"test",
             "Advertiser":"Advertiser Name",
             "Impressions":25,
             "Sites":"",
             "Locations":"",
             "Keywords":"",
             "ChannelId":3547,
             "IsActive":false,
             "PriorityId":5083,
             "PriorityName":"High Priority",
             "PriorityWeight":1,
             "Weight":1.0,
             "PassbackPriority":0,
             "DateString":"6/25/2015 - No End Date"
             "StartDateISO":"2015-06-25T18:10:00.0000000"
          }
       ],
       "MediaPlans":[
          {
             "MediaPlanStatus":1,
             "MediaPlanBookedPct":2,
             "Id":0,
             "StartDate":"2014-08-22T00:00:00",
             "EndDate":"2014-08-27T00:00:00",
             "Name":"asdf5",
             "Advertiser":"Advertiser Name",
             "Impressions":0,
             "Sites":"",
             "Locations":"",
             "Keywords":"asdf,asdf2",
             "ChannelId":3547,
             "IsActive":true,
             "PriorityId":6259,
             "PriorityName":"Site Remainder Flights",
             "PriorityWeight":10,
             "Weight":1.0,
             "PassbackPriority":0,
             "DateString":"8/22/2014 - 8/27/2014"
             "StartDateISO":"2014-08-22T00:00:00.0000000",
             "EndDateISO":""2014-08-27T00:00:00.0000000"
          }
       ],
        "Criteria":[

       ],
       "LoginId":12345,
       "IsNewMediaPlanFormat":true
     }

### Forecast Specific Parameters

**Days** - Number of days included in the forecast.

**PastImpressions**

**PastImpressions2x**

**CurrentGrowthPct**

**MediaPlanStatus** - Pitched = 1, Reserved = 2, Approved = 3, Trafficked = 4, ClosedLost = 5

**MediaPlanBookedPct** - An integer indicating how likely a media plan will be booked.

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https//api.adzerk.net/v1/forecast/queue/97cc474a-5b80-4d8a-828c-b04c90f028e6`