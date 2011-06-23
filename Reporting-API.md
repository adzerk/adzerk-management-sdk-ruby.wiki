# Reporting Endpoints

## Create a report
***

**POST http://api.adzerk.net/v1/23/report**

**Parameters**

You can specify the criteria for the report using an object title "criteria".

Properties:

**StartDate** - Date - The start date for the report

**EndDate** - Date - The end date for the report

**GroupBy** - List of strings - The values to group the report on. The possible values here are day, week, month, brandId (Advertiser), campaignId (Campaign), optionId (Flight), creativeId, adTypeId, siteId, zoneId, countryCode, metroCode, keyword.

**Top30Countries** - Boolean - If set to true only returns data from the top 30 countries as calculated by total network traffic.

**Exclude3rdParty** - Boolean - If set to true will exclude HTML/Javascript ads from the report.

**IsTotal** - Boolean - Set to true if you want to receive a single total.

**Criteria** - List of Crit objects - An unlimited number of criteria that can be applied to a report. The possible terms are brandId, campaignId, optionId, creativeId, channelId, adTypeId, siteId, zoneId, countryCode, metroCode, and keyword.

Here is a sample criteria object that will generate a daily report for the Advertiser with an id of 12 grouped by campaign:

`{'StartDate': '1/1/2011', 'EndDate': '5/16/2011', 'GroupBy': ['day','campaignId'], 'Criteria': [{'brandId': 12}]}`

Here is the result of that report in JSON:
