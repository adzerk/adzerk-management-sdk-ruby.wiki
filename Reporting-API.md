# Reporting Endpoints

## Create a queued report
***

**POST http://api.adzerk.net/v1/report/queue**

###Parameters

You can specify the criteria for the report using an object titled "criteria".

Properties:

**StartDate** - Date - The start date for the report

**EndDate** - Date - The end date for the report

**GroupBy** - List of strings - The values to group the report on. The possible values here are day, week, month, brandId, campaignId, optionId, creativeId, adTypeId, siteId, zoneId, countryCode, metroCode, keyword.

**Exclude3rdParty** - Boolean - If set to true will exclude HTML/Javascript ads from the report.

**Parameters** - List of Crit objects - An unlimited number of criteria that can be applied to a report. The possible terms are advertiserId, campaignId, flightId, creativeId, channelId, adTypeId, siteId, zoneId, countryCode, metroCode, and keyword.

(_Note_: flightId will be returned as OptionId in the report.)

#### Example Parameters
Here is a sample criteria object that will generate a daily report for the Advertiser with an id of 12 grouped by campaign:

`criteria={'StartDate': '1/1/2011', 'EndDate': '5/16/2011', 'GroupBy': ['day','campaignId'], 'Parameters': [{'brandId': 12}]}`


### Result
Returns an object with a single property, Id, which represents the GUID of the queued report.

    {
        "Id": "a87ece06-28cd-4267-9314-e830af7eaa12"
    }

Note: Report ids will only persist for 30 days from creation.

curl:

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' http://api.adzerk.net/v1/report/queue -d 'criteria={"StartDate":"01/01/2015","EndDate":"02/02/2015","GroupBy":["campaignId"], "Parameters":[{"siteId":123456}]}'`



## Poll for the result of a queued report
***

**GET http://api.adzerk.net/v1/report/queue/{id}**

### Parameters
Takes a single parameter in the URL, the GUID of a queued report.

### Result
Returns an object with the following properties:

**Id** - string - the GUID supplied in the request

**Status** - int - an enum representing the status of the queued report, with the following values:
    1 = In progress,
    2 = Complete,
    3 = Error

**Message** - string - if Status is Error, this will contain the error message, null otherwise.

**Result** - Report object - if Status is Complete, this will contain the requested report. No Result property will be returned for other Statuses. An example of the Report object is above.

### Example Report Result


    Id":"b0e0v47-be95-4f4e-8d01-090xx55gg44",
     "Status":2,
     "Result":{
        "StartDate":"2014-03-01T00:00:00",
        "EndDate":"2014-03-31T00:00:00",
        "Critiera":[],
        "LoginId":0,
        "Records":[{
          "Impressions":51431687,
          "Clicks":63328,
          "Events":{
             "1":29,
             "2":8
          },
          "Revenue":114610.83561739461402407011453,
          "TrueRevenue":89415.3015,
          "Date":"2014-03-01T00:00:00Z",
          "FirstDate":"2014-03-01T00:00:00Z",
          "LastDate":"2014-03-31T00:00:00Z",
          "CTR":0.1231303184746788492471576900,
          "Details":[
            {
              "Title":"Name of My Flight ROS CPA",
              "Impressions":107580,
              "Clicks":22,
              "Events":{
                 "1":1,
                 "2":1
              },
              "Revenue":200.000,
              "TrueRevenue":400.0,
              "Date":"2014-03-07T00:00:00Z",
              "FirstDate":"2014-03-01T00:00:00Z",
              "LastDate":"2014-03-31T00:00:00Z",
              "CTR":0.0204498977505112474437627800,
              "Details":[],
              "Grouping":{
                 "OptionId":171761,
                 "BrandId":9396,
                 "CampaignId":91385,
                 "SiteId":0,
                 "ZoneId":0,
                 "CreativeId":0,
                 "PublisherAccountId":0,
                 "AdTypeId":0,
                 "ChannelId":4811,
                 "Date":6042,
                 "DateType":"month",
                 "MetroCode":0,
                 "PriorityId":0,
                 "RateTypeId":5,
                 "Price":"200"
              },
              "eCPM":3.7181632273656813534114147611
            },
            {
              "Title":"Another Flight CPM",
              "Impressions":33994,
              "Clicks":49,
              "Events":{
              },
              "Revenue":339.940,
              "TrueRevenue":339.94,
              "Date":"2014-03-12T00:00:00Z",
              "FirstDate":"2014-03-12T00:00:00Z",
              "LastDate":"2014-03-12T00:00:00Z",
              "CTR":0.1441430840736600576572336300,
              "Details":[],
              "Grouping":{
                 "OptionId":171179,
                 "BrandId":6659,
                 "CampaignId":72467,
                 "SiteId":0,
                 "ZoneId":0,
                 "CreativeId":0,
                 "PublisherAccountId":0,
                 "AdTypeId":0,
                 "ChannelId":4811,
                 "Date":635301792000000000,
                 "DateType":"day",
                 "MetroCode":0,
                 "PriorityId":0,
                 "RateTypeId":2,
                 "Price":"10"
              },
              "eCPM":10.000000000000000000000000000
           }
           ]
