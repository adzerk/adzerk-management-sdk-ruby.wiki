# Geo-Targeting Endpoints

## Create Geo-Targeting
***

**POST http://api.adzerk.net/v1/flight/1234/geotargeting**

**Parameters**

You should post the properties below wrapped in a 'geotargeting' object. For example, the following could be used to create a new geotargeting:

    "geotargeting":{
      "CountryCode":"US",
      "Region":"NC",
      "MetroCode":560,
      "IsExclude":true
    }

Properties:

The following identifiers can be accessed by using your API key in a get request to [http://api.adzerk.net/v1/countries](http://api.adzerk.net/v1/countries) or [http://api.adzerk.net/v1/regions/{regionCode}](http://api.adzerk.net/v1/regions/{regionCode}/)

**CountryCode** - string - The 2-3 character string that denotes the country you want to target

**Region** - string - The 2-3 character string that denotes the region (or state) that you want to target

**MetroCode** - integer - The 3 digit number that denotes the metropolitan area you want to target

**IsExclude** - boolean (optional) - true: exclude location, false/null: include location

The result will include the unique geo-targeting ID that can be used to update or remove the geo-targeting in the future. The flight id is also included in the result. Here is a sample result:

    {
      "LocationId":12345,
      "FlightId":1234
      "CountryCode":"US",
      "Region":"NC",
      "MetroCode":560,
      "IsExclude":true
    }

## Update Geo-Targeting
***

**PUT http://api.adzerk.net/v1/flight/1234/geotargeting/12345**

**Parameters**

You should submit the properties below wrapped in a 'geotargeting' object. For example, the following could be used to update a geo-targeting:

    "geotargeting":{
      "CountryCode":"US",
      "Region":"NC",
      "MetroCode":560,
      "IsExclude":false
    }

Properties:

See the properties in the Create section above.

The result will include the unique geo-targeting ID that can be used to update or remove the geo-targeting in the future. Here is a sample result:

    {
      "LocationId":12345,
      "FlightId":1234,
      "CountryCode":"US",
      "Region":"NC",
      "MetroCode":560,
      "IsExclude":false
    }

## Get Geo-Targeting
***

**GET http://api.adzerk.net/v1/flight/1234/geotargeting/12345**

**Parameters**

No parameters are needed. As long as the URL has the geo-targeting Id and it belongs to your network, you'll receive the geo-targeting object you requested.

The result will include the unique geo-targeting ID that can be used to update or remove the geo-targeting in the future. Here is a sample result:

    {
      "LocationId":12345,
      "FlightId":1234,
      "CountryCode":"US",
      "Region":"NC",
      "MetroCode":560,
      "IsExclude":false
    }

## Delete Geo-Targeting
***

**GET http://api.adzerk.net/v1/flight/1234/geotargeting/12345/delete**

**Parameters**

No parameters are needed. As long as the URL has the geo-targeting Id and it belongs to your network, you'll receive a "Successfully Deleted" message.
