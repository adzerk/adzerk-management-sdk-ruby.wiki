# Flight Endpoints

## List Flights
***

**GET https://api.adzerk.net/v1/flight**

This endpoint lists all the flights in your network. 

### Query Parameters

**?isArchived** - boolean (optional) - If true, returns only archived flights. If you do not add the parameter, `isArchived` defaults to false.

**?isActive** - boolean (optional) - If true, returns only active flights. If you do not add the parameter, the endpoint will return both active and inactive flights. 

### Response

Here is the result of that call in JSON:

    {  
        "page":1,
        "pageSize":10,
        "totalPages":10,
        "totalItems":91,
        "items":[  
            {  
                "Id":12345,
                "StartDate":"2012-06-29T15:41:00",
                "Price":1.000,
                "OptionType":1,
                "Impressions":100,
                "IsUnlimited":false,
                "IsNoDuplicates":false,
                "IsFullSpeed":false,
                "Keywords":"",
                "UserAgentKeywords":"",
                "Name":"My Flight is Best Flight",
                "IsCompanion":false,
                "CampaignId":1234,
                "PriorityId":1234,
                "IsDeleted":false,
                "IsActive":true,
                "CustomTargeting":"",
                "GoalType":2,
                "RateType":1,
                "IsSunday":true,
                "IsMonday":true,
                "IsTuesday":true,
                "IsWednesday":true,
                "IsThursday":true,
                "IsFriday":true,
                "IsSaturday":true,
                "FreqCap":0,
                "FreqCapDuration":0,
                "FreqCapType":0,
                "DontAffectParentFreqCap": true,
                "DeliveryStatus":1,
                "IsArchived":null,
                "CanPassback":true,
                "PassbackSortOrder":1,
                "StartDateISO":"2012-06-29T15:41:00.0000000",
            },...

### Adding Pagination

You can paginate the list of flights. This is especially useful if your network has hundreds of flights.

To paginate the flights, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```
curl -X GET \
     -H "X-Adzerk-ApiKey:$ADZERK_API_KEY" \
     -H "Content-Type=application/x-www-form-urlencoded" \
     https://api.adzerk.net/v1/flight?pageSize=50
```

This returns the second page of 25 items per response:

```
curl -X GET \
     -H "X-Adzerk-ApiKey:$ADZERK_API_KEY" \
     -H "Content-Type=application/x-www-form-urlencoded" \
     'https://api.adzerk.net/v1/flight?pageSize=25&page=2'
```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the flights in your network.


### curl:

```
curl -X GET \
     -H "X-Adzerk-ApiKey:$ADZERK_API_KEY" \
     https://api.adzerk.net/v1/flight
```

```
curl -X GET \
     -H "X-Adzerk-ApiKey:$ADZERK_API_KEY" \
     https://api.adzerk.net/v1/flight?isArchived=true
```

```
curl -X GET \
     -H "X-Adzerk-ApiKey:$ADZERK_API_KEY" \
     https://api.adzerk.net/v1/flight?isActive=true&pageSize=5&page=4
```



## List Flights for a Campaign Id
***

**GET https://api.adzerk.net/v1/campaign/1234/flight**

This call lists all flights for a particular campaign.

### Query Parameters

**?isActive** - boolean (optional) - If true, returns only active flights. If you do not add the parameter, the endpoint will return both active and inactive flights. 

### Response

    {  
        "Id":1234,
        "Name":"The Great API Campaign",
        "StartDate":"\/Date(1293840000000)\/",
        "EndDate":null,
        "IsActive":true,
        "Price":0,
        "AdvertiserId":1234,
        "Flights":[  
            {  
                "Id":12345,
                "StartDate":"\/Date(1433721600000)\/",
                "EndDate":null,
                "NoEndDate":null,
                "Price":0.000,
                "OptionType":1,
                "Impressions":100,
                "IsUnlimited":false,
                "IsNoDuplicates":true,
                "DuplicateMode":4,
                "IsFullSpeed":false,
                "Keywords":"",
                "UserAgentKeywords":null,
                "Name":"The Great API Flight",
                "WeightOverride":null,
                "IsFreqCap":null,
                "IsCompanion":false,
                "CampaignId":1234,
                "PriorityId":1234,
                "IsDeleted":false,
                "IsActive":true,
                "GeoTargeting":null,
                "SiteZoneTargeting":null,
                "CustomTargeting":"",
                "GoalType":2,
                "RateType":1,
                "IsECPMOptimized":null,
                "ECPMOptimizePeriod":null,
                "ECPMMultiplier":null,
                "FloorECPM":null,
                "CeilingECPM":null,
                "DefaultECPM":null,
                "ECPMBurnInImpressions":null,
                "EffectiveCPMOverride":null,
                "DatePartingStartTime":null,
                "DatePartingEndTime":null,
                "IsSunday":true,
                "IsMonday":true,
                "IsTuesday":true,
                "IsWednesday":true,
                "IsThursday":true,
                "IsFriday":true,
                "IsSaturday":true,
                "FreqCap":0,
                "FreqCapDuration":0,
                "FreqCapType":0,
                "CapType":1,
                "DailyCapAmount":null,
                "LifetimeCapAmount":null,
                "DeliveryStatus":1,
                "CustomFieldsJson":null,
                "BehavioralTargeting":null,
                "CreativeMaps":null,
                "IsTargetingOptimization":null,
                "TargetingOptimizationType":null,
                "TargetingOptimizationTargetType":null,
                "TargetingOptimizationTarget":null,
                "TargetingOptimizationBurnIn":null,
                "TargetingOptimizationCanMiss":null,
                "IsArchived":null,
                "CanPassback":true,
                "PassbackSortOrder":1,
                "StartDateISO":"2015-06-08T00:00:00.0000000"
            },...
         "IsDeleted":false,
         "SalespersonId":null,
         "CustomFieldsJson":null,
         "IsArchived":null,
         "StartDateISO":"2011-01-01T00:00:00.0000000"
    }

### Adding Pagination

You can paginate the list of flights for a given campaign. This is especially useful if a campaign has hundreds of flights.

To paginate the flights, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```
curl -X GET \
     -H "X-Adzerk-ApiKey:$ADZERK_API_KEY" \
     -H "Content-Type=application/x-www-form-urlencoded" \
     https://api.adzerk.net/v1/campaign/1234/flight?pageSize=50
```

This returns the second page of 25 items per response:

```
curl -X GET \
     -H "X-Adzerk-ApiKey:$ADZERK_API_KEY" \
     -H "Content-Type=application/x-www-form-urlencoded" \
     'https://api.adzerk.net/v1/campaign/1234/flight?pageSize=25&page=2'
```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the ads in the flight.

### curl:

```
curl -X GET \
     -H "X-Adzerk-ApiKey:$ADZERK_API_KEY" \
     https://api.adzerk.net/v1/campaign/1234
``` 

```
curl -X GET \
     -H "X-Adzerk-ApiKey:$ADZERK_API_KEY" \
     https://api.adzerk.net/v1/campaign/1234?isActive=true
``` 


## Create Flight
***

**POST https://api.adzerk.net/v1/flight**

This adds a new flight to your network.

### Parameters

You should post the properties below wrapped in a 'flight' object. For example, the following could be used to create a new flight:

    flight={
      "StartDate":"1/1/2011",
      "EndDate":"12/31/2011",
      "NoEndDate":false,
      "Price":10.00,
      "GoalType": 1,
      "Impressions":10000,
      "IsUnlimited":false,
      "IsNoDuplicates":false,
      "IsFullSpeed":false,
      "Keywords":"test, test2",
      "Name":"Test",
      "IsFreqCap":false,
      "CampaignId":1234,
      "PriorityId":1234,
      "IsDeleted":false,
      "IsActive":true,
      "GeoTargeting":[{
        "CountryCode":"US",
        "Region":"NC",
        "MetroCode":560,
        "IsExclude":false
      }],
      "SiteZoneTargeting":[{
        "SiteId":123,
        "ZoneId":321,
        "IsExclude":false
      }],
      "CustomTargeting":"Age > 10",
      "IsECPMOptimized":true,
      "ECPMOptimizePeriod":30,
      "ECPMMultiplier":1.25,
      "FloorECPM":0.15,
      "CeilingECPM":0.35,
      "DefaultECPM":0.28,
      "ECPMBurnInImpressions":1000,
      "IsArchived":false,
      "BehavioralTargeting": {
        "onClick": {
          "stopShowingAdsFromFlight": true,
          "stopShowingAdsFromAdvertiser": true,
          "storeCategoriesFromFlightAsInterest": true
        },
        "onConvert": {
          "stopShowingAdsFromFlight": true,
          "stopShowingAdsFromAdvertiser": true,
          "storeCategoriesFromFlightAsInterest": true
        }
      },
      "CustomFieldsJson": "{\"SKU\":\"ROS Sidebar\"}",
      "IsTrackingConversions": true,
      "CanPassback":true,
      "PassbackSortOrder":1,
      "StartDateISO":"2011-01-01T00:00:00.00.0000000",
      "EndDateISO":"2011-12-31T00:00:00.00.0000000"
    }

### Properties:

**Name** - string - The name used to describe the flight. **Required**

**StartDate** - string - The start date for the flight. Deprecated in favor of `StartDateISO`. **Required**

**EndDate** - string - The end date for the flight. Deprecated in favor of `EndDateISO`. 

**StartDateISO** - string (optional) - The start date of the flight in ISO 8601 format. Format:

    YYYY-MM-DDTHH:MM:SS.SSSSSSS

If a `StartDateISO` contradicts the `StartDate`, the `StartDateISO` will take precedence.

**EndDateISO** - string (optional) - The end date of the flight in ISO 8601 format. If an `EndDateISO` contradicts the `EndDate`, the `EndDateISO` will take precedence.

**Price** - float/decimal - The price for the flight.

**OptionType (deprecated)** - integer (optional) - This value should and will always be 1.  Any values passed in for this will be ignored and set to 1.

**Impressions** - integer - The impression/click/conversion goal or percentage goal for this flight.

**IsUnlimited (deprecated)** - boolean - Set to false or leave as null.

**IsFullSpeed (deprecated)** - boolean - Set to false or leave as null. Please use a Percent Goal flight with your desired CapType and LifetimeCapAmount.  Any flight submitted with IsFullSpeed set to true will be converted.

**Keywords** - string - Keywords used for targeting. Separate the keywords with commas: `doge,truck,wow`

**User Agent Keywords (deprecated)**- string - Use Custom Targeting for user agent queries.

**CampaignId** - integer - The Id of the campaign you want to add this flight to. **Required**

**PriorityId** - integer - The Id of the priority you want to add this flight to. Can be created using [[Priority Endpoint]]. **Required**

**IsDeleted** - boolean - Indicates that the flight is deleted.

**IsActive** - boolean - Indicates that the flight is active. Defaults to `false` if not set.

**GoalType** - integer - This is an enum value that indicates which goal you wish to use for this flight. **Required.** Key follows:

    1 = Impressions
    2 = Percentage
    3 = Click
    7 = Any Conversions
    
**RateType** - integer (optional) - This is an enum value that indicates which rate you wish to use for this flight. Key follows:

    1 = Flat
    2 = CPM
    3 = CPC
    4 = CPA View
    5 = CPA Click
    6 = CPA Both

**CapType** - integer (optional) - This is an enum value that indicates which cap type will be used for this flight. Key:

    1 = Impressions
    2 = Clicks
    3 = Conversions

Do not set a CapType of `0` - it will be ignored. If you need to remove caps when updating a flight, set a CapType of `null`.

**DailyCapAmount** - integer (optional) - The maximum number of events of type CapType that can happen per day.

**LifetimeCapAmount** - integer (optional) - The maximum number of events of type CapType that can happen over the course of the flight.

**IsFreqCap** - boolean (optional) - Indicates that frequency capping should be enabled. If false or null, then the values for FreqCap, FreqCapDuration, and FreqCapType are ignored.

**FreqCap** - integer (optional) - The number of times that you would like the frequency cap to occur.

**FreqCapDuration** - integer (optional) - How often the frequency cap should occur.

**FreqCapType** - integer (optional) - This is an enum value to indicate which unit of time you would like frequency capping to occur. Key follows:

    1 = Hour.
    2 = Day.
    
A good way to understand frequency capping is to use the following sentence:

    Display this flight {{FreqCap}} times per {{FreqCapDuration}} {{FreqCapType}}.
    
    Or Display this flight 3 times per 6 hours.

**DontAffectParentFreqCap** - boolean (optional) - Sets whether the flight can "opt-out" of frequency cap settings imposed on it by an advertiser or campaign frequency cap.

**IsCompanion** - boolean (optional) - True to enable companion ads for this flight.

**isNoDuplicates** - boolean (optional) - True to enable no duplicates for this flight. IsCompanion must be set to false when this setting is true, and vice versa.

**duplicateMode** - integer (optional) - This is an enum value to indicate which level no duplicates should be enforced on. Key follows:

    1: Flight
    2: Campaign
    3: Advertiser
    4: Creative
  
**DatePartingStartTime** - string (optional) - An 8 character string that indicates when Day Parting should start. It should use the format of HH:MM:SS, or 21:00:00.

**DatePartingEndTime** - string (optional) - An 8 character string that indicates when Day Parting should end. It should use the format of HH:MM:SS, or 21:00:00.

**DatePartingStartTimeISO** - string (optional) - The date parting start time in ISO 8601 format. If a `DatePartingStartTimeISO` contradicts the `DatePartingStartTime`, the `DatePartingStartTimeISO` will take precedence.

**DatePartingEndTimeISO** - string (optional) - The date parting end time in ISO 8601 format. If a `DatePartingEndTimeISO` contradicts the `DatePartingEndTime`, the `DatePartingEndTimeISO` will take precedence.

**IsSunday** - boolean (optional) - If you choose to only show your flight on Sunday, this value should be true.

**IsMonday** - boolean (optional) - If you choose to only show your flight on Monday, this value should be true.

**IsTuesday** - boolean (optional) - If you choose to only show your flight on Tuesday, this value should be true.

**IsWednesday** - boolean (optional) - If you choose to only show your flight on Wednesday, this value should be true.

**IsThursday** - boolean (optional) - If you choose to only show your flight on Thursday, this value should be true.

**IsFriday** - boolean (optional) - If you choose to only show your flight on Friday, this value should be true.

**IsSaturday** - boolean (optional) - If you choose to only show your flight on Saturday, this value should be true.
  

**GeoTargeting** - a List of GeoTargeting objects, you can also use IsExclude to exclude locations:

-- The following identifiers can be accessed by using your API key in a get request to [https://api.adzerk.net/v1/countries](https://api.adzerk.net/v1/countries) or [https://api.adzerk.net/v1/region/{regionCode}](https://api.adzerk.net/v1/regions/{regionCode}/)

-- **CountryCode** - string - The 2-3 character string that denotes the country you want to target

-- **Region** - string - The 2-3 character string that denotes the region (or state) that you want to target

-- **MetroCode** - integer - The 3 digit number that denotes the metropolitan area you want to target

**SiteZoneTargeting** - a List of SiteZoneTargeting objects

-- **SiteId** - integer - id of the site being targeted

-- **ZoneId** - integer - id of the zone being targeted

-- **IsExclude** - boolean - whether or not the site is included or excluded

**CustomTargeting** - string - Zerkel query string used to target ads in this flight. Note that the maximum string length is 1000 characters. If a request exceeds this length, we will return a 400 status with the message:

```{
    "message": "Error: CustomTargeting for flights is limited to a max of 1000 characters. You entered XXXX characters."
}```

**IsECPMOptimized** - boolean - whether ECPM Optimization is enabled for the flight.

**ECPMOptimizePeriod** - Timeframe to optimize for (you can go back up to 90 days)

**ECPMMultiplier** - The final eCPM will be multiplied by this amount.

**FloorECPM** - Minimum eCPM that will be calculated.

**CeilingECPM** - Maximum eCPM that will be calculated.

**DefaultECPM** - This is the eCPM that will be used while the Flight is in burn-in mode.

**ECPMBurnInImpressions** - The amount of impressions per creative to show before using the calculated eCPM over the default eCPM.

**IsArchived** - boolean (optional) -  BETA - Sets whether the flight is archived. This prevents it from serving and removes it from the list of flights (both in the UI and when you GET flight for your account).

**DeliveryStatus** - integer - read-only - this value corresponds to the status of the flight:

    0 = Pending
    1 = Healthy
    2 = BorderLine
    3 = InDanger
    4 = Finished
    5 = Underdelivered

**BehavioralTargeting** - contains booleans (3 each) grouped by `onClick` and `onConvert`. See the example above. These 6 booleans correspond to the checkboxes in the Behavioral Targeting section of the flight page. All of these are false by default. Changing them to true will set it so that once a user clicks/converts on an ad from this flight, it will stop showing him/her ads from this flight or advertiser, or store this flight's categories as an interest for the user when he/she clicks/converts on an ad.

**CustomFieldsJson** - string (optional) - if your network is set up for custom fields, you can set them either via the UI or with this field in the API. You must supply a valid, escaped JSON string containing values for each of your custom fields. For example, if the only custom field you have is a drop-down box to select SKU values, and one of the possible SKU values is "ROS Sidebar", you can set the SKU of a flight to "ROS Sidebar" like this:

    "CustomFieldsJson": "{\"SKU\":\"ROS Sidebar\"}"

**CreativeMaps** - array (**deprecated**) - displays creative flight maps (ads) for the flight. This is useful when viewing a list of flights, but adding creative flight maps using a POST or PUT is **no longer supported**. 

**IsTargetingOptimized** - boolean - BETA - Sets whether the flight is targeting optimized.

**TargetingOptimizationTarget** - float - BETA - The goal value you are targeting. If you want to serve a 0.75% CTR, set the `TargetingOptimizationTarget` to 0.75.

**TargetingOptimizationType** - integer - BETA - The type of inventory that is competing for your flight. For example, if you are optimizing performance across sites, set the `TargetingOptimizationType` to 1.

**TargetingOptimizationTargetType** - integer - BETA The performance metric you are optimizing for. For example, if you are optimizing for CTR, set the TargetingOptimizationTargetType to 1.

**TargetingOptimizationBurnIn** - integer - BETA - The number of impressions to serve before optimization takes place. This allows us to establish a baseline of performance. The number of BurnIn impressions will depend on your traffic volume, but you shouldn’t optimize using less than 1000 impressions at the minimum.

**TargetingOptimizationCanMiss** - boolean - BETA - _coming soon_ - Sets whether the ad engine is allowed to exceed the goals of the flight/ad in order to reach the targeting optimization goal. Defaults to false. (Note that caps cannot be overridden.)

**IsTrackingConversions** - boolean (optional) - Sets whether conversion tracking endpoints or pixels are enabled for this flight, which allows you to report on conversions. 

**CanPassback** - boolean (optional) - Sets whether a flight in an adChained-enabled priority can pass back to the next flight in the adChain.

**PassbackSortOrder** - integer (optional) - Sets the order of a flight in the adChain. 

Setting two flights to the same `PassbackSortOrder` will cause the flights to be chosen randomly. 

Setting `PassbackSortOrder` to 0 will cause the flight to appear as "--" in the UI, but the flight will still be part of the adChain. This is *not* recommended.

Note that `PassbackSortOrder` is a transient value that can be modified by internal processes in the UI. Although the value may change, the actual sort order of flights in the adChain will remain consistent. 


### Response

The result will include the unique flight ID that can be used to update or remove the flight in the future. Here is a sample result:

    {
      "Id":1234,
      "StartDate": "/Date(1420070400000)/",
      "EndDate": "/Date(1448928000000)/",
      "NoEndDate":false,
      "Price":10.00,
      "OptionType":1,
      "Impressions":10000,
      "IsUnlimited":false,
      "IsNoDuplicates":false,
      "IsFullSpeed":false,
      "Keywords":"test, test2",
      "Name":"Test",
      "IsFreqCap":false,
      "CampaignId":1234,
      "PriorityId":1234,
      "DeliveryStatus":0,
      "IsDeleted":false,
      "IsActive":true,
      "GeoTargeting":[{
        "CountryCode":"US",
        "Region":"NC",
        "MetroCode":560,
        "IsExclude":false
      }],
      "SiteZoneTargeting":[{
        "SiteId":123,
        "ZoneId":321,
        "IsExclude":false
      }],
      "CustomTargeting": null,
      "GoalType": 2,
      "RateType": 2,
      "IsECPMOptimized": null,
      "ECPMOptimizePeriod": null,
      "ECPMMultiplier": null,
      "FloorECPM": null,
      "CeilingECPM": null,
      "DefaultECPM": null,
      "ECPMBurnInImpressions": null,
      "EffectiveCPMOverride": null,
      "DatePartingStartTime": null,
      "DatePartingEndTime": null,
      "DatePartingStartTimeISO": null,
      "DatePartingEndTimeISO": null,
      "IsSunday": null,
      "IsMonday": null,
      "IsTuesday": null,
      "IsWednesday": null,
      "IsThursday": null,
      "IsFriday": null,
      "IsSaturday": null,
      "FreqCap": 0,
      "FreqCapDuration": 0,
      "FreqCapType": 0,
      "CapType": null,
      "DailyCapAmount": null,
      "LifetimeCapAmount": null,
      "DeliveryStatus": 0,
      "CustomFieldsJson": "{\"SKU\":\"ROS Sidebar\"}",
      "BehavioralTargeting": null,
      "CreativeMaps": null,
      "IsTargetingOptimization": null,
      "TargetingOptimizationType": null,
      "TargetingOptimizationTargetType": null,
      "TargetingOptimizationTarget": null,
      "TargetingOptimizationBurnIn": null,
      "TargetingOptimizationCanMiss": null,
      "IsArchived": null,
      "IsTrackingConversions": false,
      "CanPassback":true,
      "PassbackSortOrder":1,
      "StartDateISO": "2015-01-01T00:00:00.0000000",
      "EndDateISO": "2015-12-01T00:00:00.0000000"
    }


### curl:

```
curl -X POST \
     -H "X-Adzerk-ApiKey:$ADZERK_API_KEY" \
     https://api.adzerk.net/v1/flight \
     -d 'flight={"Name":"Test Flight", \
                 "StartDate":"1/1/2015", \
                 "EndDate":"12/1/2015", \
                 "CampaignId":12345, \
                 "PriorityId":12345, \
                 "GoalType":2, \
                 "IsActive":true, \
                 "Price":1, \
                 "Impressions":100, \
                 "Keywords":"doge,truck,wow", \
                 "RateType":2, \
                 "NoEndDate":false, \
                 "IsUnlimited":false}'
```

## Update Flight
***

**PUT https://api.adzerk.net/v1/flight/12345**

### Parameters

You should submit the properties below wrapped in a 'flight' object. For example, the following is the minimum used to update a flight:

    flight={  
        "Id":12345,
        "Name":"Flight Name",
        "StartDate":"1/1/2015",
        "CampaignId":12345,
        "PriorityId":1234,
        "GoalType":2,
        "Impressions":100,
        "NoEndDate":true,
        "IsUnlimited":false,
        "IsArchived":true
    }

### Properties:

See the properties in the Create section above.

The result will include the unique flight ID that can be used to update or remove the flight in the future. Here is a sample result:

     {
      "Id":1234,
      "StartDate": "/Date(1420070400000)/",
      "EndDate": "/Date(1448928000000)/",
      "NoEndDate":false,
      "Price":10.00,
      "OptionType":1,
      "Impressions":10000,
      "IsUnlimited":false,
      "IsNoDuplicates":false,
      "IsFullSpeed":false,
      "Keywords":"test, test2",
      "Name":"Test",
      "IsFreqCap":false,
      "CampaignId":1234,
      "PriorityId":1234,
      "DeliveryStatus":0,
      "IsDeleted":false,
      "IsActive":true,
      "GeoTargeting":[{
        "CountryCode":"US",
        "Region":"NC",
        "MetroCode":560,
        "IsExclude":false
      }],
      "SiteZoneTargeting":[{
        "SiteId":123,
        "ZoneId":321,
        "IsExclude":false
      }],
      "CustomTargeting": null,
      "GoalType": 2,
      "RateType": 2,
      "IsECPMOptimized": null,
      "ECPMOptimizePeriod": null,
      "ECPMMultiplier": null,
      "FloorECPM": null,
      "CeilingECPM": null,
      "DefaultECPM": null,
      "ECPMBurnInImpressions": null,
      "EffectiveCPMOverride": null,
      "DatePartingStartTime": null,
      "DatePartingEndTime": null,
      "IsSunday": null,
      "IsMonday": null,
      "IsTuesday": null,
      "IsWednesday": null,
      "IsThursday": null,
      "IsFriday": null,
      "IsSaturday": null,
      "FreqCap": 0,
      "FreqCapDuration": 0,
      "FreqCapType": 0,
      "CapType": null,
      "DailyCapAmount": null,
      "LifetimeCapAmount": null,
      "DeliveryStatus": 0,
      "CustomFieldsJson": "{\"SKU\":\"ROS Sidebar\"}",
      "BehavioralTargeting": null,
      "CreativeMaps": null,
      "IsTargetingOptimization": null,
      "TargetingOptimizationType": null,
      "TargetingOptimizationTargetType": null,
      "TargetingOptimizationTarget": null,
      "TargetingOptimizationBurnIn": null,
      "TargetingOptimizationCanMiss": null,
      "IsArchived":true,
      "CanPassback":true,
      "PassbackSortOrder":1,
      "StartDateISO":"2015-01-01T00:00:00.0000000",
      "EndDateISO":"2015-12-01T00:00:00.0000000"
    }

### curl:

```
curl -X PUT \
     -H "X-Adzerk-ApiKey:$ADZERK_API_KEY" \
     -d 'flight={"Id":12345, \
                 "Name":"Flight Name", \
                 "StartDate":"1/1/2015", \
                 "CampaignId":12345, \
                 "PriorityId":12345, \
                 "GoalType":2, \
                 "Impressions":100, \
                 "NoEndDate":true, \
                 "IsUnlimited":false}' \
     https://api.adzerk.net/v1/flight/12345
```

## Get Flight
***

**GET https://api.adzerk.net/v1/flight/12345**

This returns the parameters for a specific flight.

### Query Parameters

**?excludeAds** - boolean (optional) - If true, the endpoint returns only the flight metadata without ad objects. This is useful if your flight contains more than several hundred ads. `excludeAds` defaults to false.

### Response

The result will include the unique flight ID that can be used to update or remove the flight in the future. Here is a sample result:

    {  
        "Id":12345,
        "StartDate":"\/Date(1433721600000)\/",
        "EndDate":null,
        "NoEndDate":null,
        "Price":0.000,
        "OptionType":1,
        "Impressions":100,
        "IsUnlimited":false,
        "IsNoDuplicates":true,
        "DuplicateMode":4,
        "IsFullSpeed":false,
        "Keywords":"",
        "UserAgentKeywords":null,
        "Name":"The Great API Flight",
        "WeightOverride":null,
        "IsFreqCap":null,
        "IsCompanion":false,
        "CampaignId":12345,
        "PriorityId":1234,
        "IsDeleted":false,
        "IsActive":true,
        "GeoTargeting":[  
            {  
                "LocationId":1234567,
                "FlightId":0,
                "CountryCode":"US",
                "Region":"NC",
                "MetroCode":560,
                "IsExclude":null
            }
        ],
        "SiteZoneTargeting":[  
            {  
                "Id":123456,
                "FlightId":12345,
                "SiteId":12345,
                "ZoneId":null,
                "IsExclude":true
            }
        ],
        "CustomTargeting":"",
        "GoalType":2,
        "RateType":1,
        "IsECPMOptimized":null,
        "ECPMOptimizePeriod":null,
        "ECPMMultiplier":null,
        "FloorECPM":null,
        "CeilingECPM":null,
        "DefaultECPM":null,
        "ECPMBurnInImpressions":null,
        "EffectiveCPMOverride":null,
        "DatePartingStartTime":null,
        "DatePartingEndTime":null,
        "IsSunday":true,
        "IsMonday":true,
        "IsTuesday":true,
        "IsWednesday":true,
        "IsThursday":true,
        "IsFriday":true,
        "IsSaturday":true,
        "FreqCap":0,
        "FreqCapDuration":0,
        "FreqCapType":0,
        "CapType":1,
        "DailyCapAmount":null,
        "LifetimeCapAmount":null,
        "DeliveryStatus":1,
        "CustomFieldsJson":"{\"SKU\":\"\"}",
        "BehavioralTargeting":null,
        "CreativeMaps":[  
            {  
                "Id":12345,
                "CampaignId":12345,
                "FlightId":12345,
                "ZoneId":0,
                "SiteId":0,
                "Iframe":null,
                "PublisherAccountId":0,
                "Impressions":100,
                "Percentage":0,
                "DistributionType":1,
                "IsDeleted":false,
                "IsActive":true,
                "Creative":{  
                    "Id":12345,
                    "Title":"The Great API Creative",
                    "ImageName":"99b3fbfdd2e8491295c9d0d5dc4d5a2f.gif",
                    "Url":"https://adzerk.com",
                    "Body":"\"\"",
                    "AdvertiserId":12345,
                    "IsActive":true,
                    "AdTypeId":5,
                    "Alt":"New alt tag",
                    "IsDeleted":null,
                    "IsSync":null,
                    "IsHTMLJS":false,
                    "Metadata":null,
                    "ImageLink":"httpss://static.adzerk.net/Advertisers/99b3fbfdd2e8491295c9d0d5dc4d5a2f.gif"
                },
                "CustomTargeting":"",
                "FreqCap":0,
                "FreqCapDuration":0,
                "FreqCapType":0,
                "StartDate":null,
                "EndDate":null,
                "GoalType":0,
                "Goal":null,
                "IsGoalOverride":null,
                "IsStartEndDateOverride":null,
                "ActiveKeywords":[  

                ],
                "RtbCustomFields":null
            }
        ],
        "IsTargetingOptimization":null,
        "TargetingOptimizationType":null,
        "TargetingOptimizationTargetType":null,
        "TargetingOptimizationTarget":null,
        "TargetingOptimizationBurnIn":null,
        "TargetingOptimizationCanMiss":null,
        "IsArchived":null,
        "CanPassback":true,
        "PassbackSortOrder":1,
        "StartDateISO":"2015-06-08T00:00:00.0000000"
    }

### curl:

```
curl -X GET \
     -H "X-Adzerk-ApiKey:$ADZERK_API_KEY" \
     https://api.adzerk.net/v1/flight/12345
```

```
curl -X GET \
     -H "X-Adzerk-ApiKey:$ADZERK_API_KEY" \
     https://api.adzerk.net/v1/flight/12345?excludeAds=true
```
