# Site and Zone Targeting Endpoints

## Create Site/Zone Targeting
***

**POST http://api.adzerk.net/v1/flight/1234/sitezonetargeting**

**Parameters**

You should post the properties below wrapped in a 'sitezone' object. For example, the following could be used to create a new site/zone targeting:

    "sitezone":{
      "SiteId":123,
      "ZoneId":321,
      "IsExclude":false
    }

Properties:

**SiteId** - integer - The ID of the site that can be created using [[Site Endpoints]].

**ZoneId** - integer - The ID of the zone that can be created using [[Zone Endpoints]]

**IsExclude** - boolean - Indicates whether the targeting is include or exclude.

The result will include the unique site/zone targeting ID that can be used to update or remove the site/zone targeting in the future. The flight id is also included in the result. Here is a sample result:

    {
      "Id":12345,
      "FlightId":1234
      "SiteId":123,
      "ZoneId":321,
      "IsExclude":false
    }

## Update Site/Zone Targeting
***

**PUT http://api.adzerk.net/v1/flight/1234/sitezonetargeting/12345**

**Parameters**

You should submit the properties below wrapped in a 'sitezone' object. For example, the following could be used to update a site/zone targeting:

    "sitezone":{
      "SiteId":123,
      "ZoneId":321,
      "IsExclude":false
    }

Properties:

See the properties in the Create section above.

The result will include the unique site/zone targeting ID that can be used to update or remove the site/zone targeting in the future. Here is a sample result:

    {
      "Id":12345,
      "FlightId":1234,
      "SiteId":123,
      "ZoneId":321,
      "IsExclude":false
    }

## Get Site/Zone Targeting
***

**GET http://api.adzerk.net/v1/flight/1234/sitezonetargeting/12345**

**Parameters**

No parameters are needed. As long as the URL has the site/zone targeting Id and it belongs to your network, you'll receive the site/zone targeting object you requested.

The result will include the unique site/zone targeting ID that can be used to update or remove the site/zone targeting in the future. Here is a sample result:

    {
      "Id":12345,
      "FlightId":1234,
      "SiteId":123,
      "ZoneId":321,
      "IsExclude":false
    }

## Delete Site/Zone Targeting
***

**GET http://api.adzerk.net/v1/flight/1234/sitezonetargeting/12345/delete**

**Parameters**

No parameters are needed. As long as the URL has the site/zone targeting Id and it belongs to your network, you'll receive a "Successfully Deleted" message.
