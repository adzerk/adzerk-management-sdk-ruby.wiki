#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#sitezone-targeting) for the new page.     

##Deprecated instructions

Create Site/Zone Targeting
***

**POST https://api.adzerk.net/v1/flight/1234/sitezonetargeting**

This endpoint targets a flight to a site and/or zone.

### Parameters

You should post the properties below wrapped in a 'sitezone' object. For example, the following could be used to create a new site/zone targeting:

    sitezone={
      "FlightId":12345
      "SiteId":123,
      "ZoneId":321,
      "IsExclude":false
    }

### Properties:

**SiteId** - integer - The ID of the site that can be created using [[Site Endpoints]]. *Required*

**ZoneId** - integer - The ID of the zone that can be created using [[Zone Endpoints]]

**IsExclude** - boolean - Indicates whether the targeting is include or exclude.

### Response

The result will include the unique site/zone targeting ID that can be used to update or remove the site/zone targeting in the future. The flight id is also included in the result. Here is a sample result:

    {
      "Id":12345,
      "FlightId":1234
      "SiteId":123,
      "ZoneId":321,
      "IsExclude":false
    }

### curl:

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/flight/12345/sitezonetargeting -d 'sitezone={"FlightId":12345,"SiteId":1234,"ZoneId":1234,"IsExclude":"true"}'`


## Update Site/Zone Targeting
***

**PUT https://api.adzerk.net/v1/flight/1234/sitezonetargeting/12345**

This updates the details of site/zone targeting. For example, you may change the targeted site, or add or remove a zone.

### Parameters

You should submit the properties below wrapped in a 'sitezone' object. For example, the following could be used to update a site/zone targeting:

    sitezone={
      "SiteId":123,
      "ZoneId":321,
      "IsExclude":false
    }

### Properties

See the properties in the Create section above.

### Response

The result will include the unique site/zone targeting ID that can be used to update or remove the site/zone targeting in the future. Here is a sample result:

    {
      "Id":12345,
      "FlightId":1234,
      "SiteId":123,
      "ZoneId":321,
      "IsExclude":false
    }

### curl

 `curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/flight/12345/sitezonetargeting/123456 -d 'sitezone={"FlightId":12345,"SiteId":1234,"ZoneId":12345,"IsExclude":"false"}'`

## Get Site/Zone Targeting
***

**GET https://api.adzerk.net/v1/flight/1234/sitezonetargeting/12345**

This returns the properties for a specific site/zone Targeting ID.

### Parameters

No parameters are needed. As long as the URL has the site/zone targeting Id and it belongs to your network, you'll receive the site/zone targeting object you requested.

### Response

The result will include the unique site/zone targeting ID that can be used to update or remove the site/zone targeting in the future. Here is a sample result:

    {
      "Id":12345,
      "FlightId":1234,
      "SiteId":123,
      "ZoneId":321,
      "IsExclude":false
    }

### curl:

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/flight/12345/sitezonetargeting/123456` 


## Delete Site/Zone Targeting
***

**GET https://api.adzerk.net/v1/flight/1234/sitezonetargeting/12345/delete**

This removes site/zone targeting from a flight.

### Parameters

No parameters are needed. 

### Response

As long as the URL has the site/zone targeting Id and it belongs to your network, you'll receive the message:

`"Successfully Deleted"`

### curl: 

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/flight/1234/sitezonetargeting/123456/delete` 



