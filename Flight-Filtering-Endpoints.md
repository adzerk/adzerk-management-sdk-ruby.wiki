# We have updated our documentation! Check [here](http://dev.adzerk.com/reference#flight-category) for the new page.     

## Deprecated instructions

Get flights in an account 

Description

The endpoint returns a stream of line-delimited JSON where each line of output is a single JSON object representing one flight.

The flight object contains the properties of the flight as well as an array of the `AdIds` associated with that flight. Note that the endpoint does _not_ return ad objects. 

By default, the endpoint returns all flights saved in an account. To filter flights by:

- Start Date
- End Date
- active status
- archived status

use one or more query parameters described below in Arguments.

#### Filtering behavior

Use the `StartDate` and `EndDate` query parameters to filter flights by a range time periods. For example, `?beforeStartDate:2017-01-01&afterStartDate:2016-11-30` returns all flights with a `StartDate` between 2016-12-01 and 2016-12-31. `?afterStartDate:2016-11-30` returns all flights with a `StartDate` of 2016-12-01 or later.

You can also use `StartDate` and `EndDate` query parameters in combination, which will only return flights that fall within _both_ those ranges. 

Besides `beforeEndDate` and `afterEndDate`, you can also include the `noEndDate=true` query parameter. This will return any flights without an `EndDate` set _in addition to_ any flights filtered by an `EndDate` range. 


### Definition

GET https://api.adzerk.net/v1/fast/flight

### Arguments

|Name|Data Type|Required|Description|Format|Default|
|---|---|---|---|---|---|
|`isActive`|boolean|N|only return flights where `IsActive` is [true/false]|boolean|true|
|`isArchived`|boolean|N|only return flights where `IsArchived` is [true/false]|boolean|false|
|`beforeStartDate`|string|N|only return flights where `StartDate` is before the provided date. HH:MM:SS optional|YYYY-MM-DD HH:MM:SS| |
|`afterStartDate`|string|N|only return flights where `StartDate` is after the provided date. HH:MM:SS optional|YYYY-MM-DD HH:MM:SS| |
|`beforeEndDate`|string|N|only return flights where `EndDate` is before the provided date. HH:MM:SS optional|YYYY-MM-DD HH:MM:SS| |
|`afterEndDate`|string|N|only return flights where `EndDate` is after the provided date. HH:MM:SS optional|YYYY-MM-DD HH:MM:SS| |
|`noEndDate`|boolean|N|only return flights where `EndDate` is null|boolean|results include flights with AND without an `EndDate`.|



### Example Requests

#### curl

- `curl -N https://api.adzerk.net/v1/fast/flight -H X-Adzerk-ApiKey:<API-KEY>`

- `curl -N "https://api.adzerk.net/v1/fast/flight?beforeStartDate=2014-01-01&noEndDate=true&isActive=false" -H X-Adzerk-ApiKey:<API-KEY>`

### Example Responses

|Name|Data Type|Description|
|---|---|---|
|`LastModifiedDate`|string|The date/time the flight was last updated|
|`CustomFieldsJson`|string|An object of custom fields available for the flight and their values|
|`StartDate`|string|The start date for the flight. YYYY-MM-DD HH:MM:SS|
|`PriorityId`|int|The priority the flight belongs to|
|`IsDeleted`|boolean|If the flight is set as deleted|
|`Id`|int|The ID of the flight|
|`IsNoDuplicates`|boolean|If the flight is set to not serve more than once per ad request|
|`IsArchived`|boolean|If the flight is archived|
|`RateType`|int|Enum value for the Rate of the flight|
|`FreqCap`|int|The value of the frequency cap|
|`IsCompanion`|boolean|If the all the ads in the flight must be served together|
|`CanPassback`|boolean|If the flight can pass back to the next flight in an adChain|
|`CapType`|int|Enum value for the Cap of the flight|
|`Price`|int|The Price of the flight|
|`IsActive`|boolean|If the flight is Active and available to serve|
|`FreqCapType`|int|The unit of time for frequency capping|
|`CustomTargeting`|string|A JSON custom targeting query|
|`IsTrackingConversions`|boolean|If the flight is set to track conversions|
|`FreqCapDuration`|int|How often a frequency cap should occur|
|`PassbackSortOrder`|int|The order of the flight in its priority's adChain|
|`GoalType`|int|Enum value for the Goal type of the flight|
|`DailyCapAmount`|int|When a cap is set, the max events allowed per day|
|`Name`|string|The name of the flight|
|`LifetimeCapAmount`|int|When a cap is set, the max events allowed per the lifetime of the flight|
|`AdvertiserId`|int|The advertiser the flight belongs to|
|`Keywords`|string|The keyword targeting set on the flight|
|`EndDate`|string|The end date for the flight. YYYY-MM-DD HH:MM:SS|
|`AdIds`|array|The IDs of the ads associated with the flight|
|`Impressions`|int|The Goal of the flight|
|`CampaignId`|int|The campaign the flight belongs to|


#### curl

```
{
  "LastModifiedDate": "2016-12-08T21:34:32Z",
  "CustomFieldsJson": "{\"Currency\":\"USD: US Dollars\"}",
  "StartDate": "2016-12-08T00:00:00Z",
  "PriorityId": 1234,
  "IsDeleted": false,
  "Id": 1234567,
  "IsNoDuplicates": false,
  "IsArchived": null,
  "RateType": 1,
  "FreqCap": 0,
  "IsCompanion": false,
  "CanPassback": false,
  "CapType": 1,
  "Price": 0,
  "IsActive": true,
  "FreqCapType": 0,
  "CustomTargeting": "",
  "IsTrackingConversions": false,
  "FreqCapDuration": 0,
  "PassbackSortOrder": null,
  "GoalType": 2,
  "DailyCapAmount": null,
  "Name": "There's a Flight",
  "LifetimeCapAmount": null,
  "AdvertiserId": 12345,
  "Keywords": "",
  "EndDate": null,
  "AdIds": [
    1234567
  ],
  "Impressions": 100,
  "CampaignId": 123456
}
```


