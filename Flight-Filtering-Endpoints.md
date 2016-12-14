# Flight Filtering Endpoints

## Get flights in an account 

### Description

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

- `curl -N "https://api.adzerk.net/v1/fast/flight&beforeStartDate=2014-01-01&noEndDate=true&isActive=false" -H X-Adzerk-ApiKey:<API-KEY>`

### Example Responses

|Name|Data Type|Description|
|---|---|---|
|`LastModifiedDate`|string|TBA|
|`CustomFieldsJson`|string|TBA|
|`StartDate`|string|TBA|
|`PriorityId`|int|TBA|
|`IsDeleted`|boolean|TBA|
|`Id`|int|TBA|
|`IsNoDuplicates`|boolean|TBA|
|`IsArchived`|boolean|TBA|
|`RateType`|int|TBA|
|`FreqCap`|int|TBA|
|`IsCompanion`|boolean|TBA|
|`CanPassback`|boolean|TBA|
|`CapType`|int|TBA|
|`Price`|int|TBA|
|`IsActive`|boolean|TBA|
|`FreqCapType`|int|TBA|
|`CustomTargeting`|string|TBA|
|`IsTrackingConversions`|boolean|TBA|
|`FreqCapDuration`|int|TBA|
|`PassbackSortOrder`|int|TBA|
|`GoalType`|int|TBA|
|`DailyCapAmount`|int|TBA|
|`Name`|string|TBA|
|`LifetimeCapAmount`|int|TBA|
|`AdvertiserId`|int|TBA|
|`Keywords`|string|TBA|
|`EndDate`|string|TBA|
|`AdIds`|array|TBA|
|`Impressions`|int|TBA|
|`CampaignId`|int|TBA|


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


