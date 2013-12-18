# Reporting Endpoints

## Create a report
***

**POST http://api.adzerk.net/v1/report**

**Parameters**

You can specify the criteria for the report using an object titled "criteria".

Properties:

**StartDate** - Date - The start date for the report

**EndDate** - Date - The end date for the report

**GroupBy** - List of strings - The values to group the report on. The possible values here are day, week, month, advertiserId, campaignId, flightId, creativeId, adTypeId, siteId, zoneId, countryCode, metroCode, keyword.

**Top30Countries** - Boolean - If set to true only returns data from the top 30 countries as calculated by total network traffic.

**Exclude3rdParty** - Boolean - If set to true will exclude HTML/Javascript ads from the report.

**IsTotal** - Boolean - Set to true if you want to receive a single total.

**Parameters** - List of Crit objects - An unlimited number of criteria that can be applied to a report. The possible terms are advertiserId, campaignId, flightId, creativeId, channelId, adTypeId, siteId, zoneId, countryCode, metroCode, and keyword.

(_Note_: flightId will be returned as OptionId in the report.)

Here is a sample criteria object that will generate a daily report for the Advertiser with an id of 12 grouped by campaign:

`criteria={'StartDate': '1/1/2011', 'EndDate': '5/16/2011', 'GroupBy': ['day','campaignId'], 'Parameters': [{'brandId': 12}]}`

Here is the result of that report in JSON:

    {
      "StartDate":"\/Date(1234567800000+0000)\/",
      "EndDate":"\/Date(1234567800000+0000)\/",
      "Criteria":[],
      "LoginId":0,
      "Records"[{
        "Impressions":123456,
        "Clicks":1234,
        "Date":"\/Date(1234567800000)\/",
        "FirstDate":"\/Date(1234567800000)\/",
        "LastDate":"\/Date(1234567800000)\/",
        "CTR":0.1234567,
        "Details":[{
          "Impressions":123456,
          "Clicks":1234,
          "Date":"\/Date(1234567800000)\/",
          "FirstDate":"\/Date(-1234567800000+0000)\/",
          "LastDate":"\/Date(-1234567800000+0000)\/",
          "CTR":0.1234567,
          "Details":[],
          "Grouping":{
            "OptionId":0,
            "BrandId":0,
            "CampaignId":0,
            "SiteId":0,
            "ZoneId":0,
            "CreativeId":0,
            "AdTypeId":0,
            "ChannelId":0,
            "Date":12345,
            "DateType":"month",
            "MetroCode":0
          }
        }],
        "DateType":"month"
      }],
      "OptionRecords":[],
      "IsTotal":false,
      "Grouping":["month"],
      "TotalImpressions":123456,
      "TotalClicks":1234,
      "TotalCTR":0.1234567
    }