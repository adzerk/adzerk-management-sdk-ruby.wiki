#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#geo-targeting-endpoints-1) for the new page.     

##Deprecated instructions

Geo-targeting endpoints target flights to serve to specific geographical locations.

Create Geo-Targeting
***

**POST https://api.adzerk.net/v1/flight/1234/geotargeting**

This targets a flight to a geographical area, either inclusively (only show the flight in this area) or exclusively (show the flight everywhere except this area). 

To add multiple geo-targeting locations, make multiple requests to the endpoint. Each will have their own `LocationId`. 

### Parameters

You should post the properties below wrapped in a 'geotargeting' object. For example, the following could be used to create a new geotargeting:

    geotargeting={
      "FlightId": 12345,
      "CountryCode":"US",
      "Region":"NC",
      "MetroCode":560,
      "IsExclude":true
    }


### Properties

**CountryCode** - string - The 2-3 character string that denotes the country you want to target

**Region** - string - The 2-3 character string that denotes the region (or state) that you want to target

**MetroCode** - integer - The 3 digit number that denotes the metropolitan area you want to target

**IsExclude** - boolean (optional) - true: exclude location, false/null: include location

### Response

The result will include the unique geo-targeting ID that can be used to update or remove the geo-targeting in the future. The flight id is also included in the result. Here is a sample result:

    {
      "LocationId":1234567,
      "FlightId":1234
      "CountryCode":"US",
      "Region":"NC",
      "MetroCode":560,
      "IsExclude":true
    }


### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/flight/12345/geotargeting -d 'geotargeting={"FlightId":12345,"CountryCode":"US","Region":"NC","MetroCode":560}'`

### List Geo-Location Codes

To view a list of all geographical areas and codes, make a GET request to [https://api.adzerk.net/v1/countries](https://api.adzerk.net/v1/countries). This will return a ~400 KB JSON object.

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/countries`

### List Metro Codes in a Region

You can view the `MetroCodes` within a specific `Region` via a GET request to [https://api.adzerk.net/v1/region/{regionCode}](https://api.adzerk.net/v1/regions/{regionCode}/). For example, here are the codes for Region `NC`:

    [  
        {  
            "regionCodes":null,
            "Name":"Charlotte, NC",
            "Code":"517"
        },
        {  
            "regionCodes":null,
            "Name":"Greensboro-Winston Salem, NC",
            "Code":"518"
        },
        {  
            "regionCodes":null,
            "Name":"Greenville-New Bern-Washington, NC",
            "Code":"545"
        },
        {  
            "regionCodes":null,
            "Name":"Wilmington, NC",
            "Code":"550"
        },
        {  
            "regionCodes":null,
            "Name":"Raleigh-Durham (Fayetteville), NC",
            "Code":"560"
        }
    ]

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/region/NC`


### List Regions in a Country

You can view the `Regions` within a specific `Country` via a GET request to [https://api.adzerk.net/v1/country/{countryCode}/regions?version=2](https://api.adzerk.net/v1/country/{countryCode}/regions?version=2). For example, here are the codes for Country `BH`:

```
{
  "Name": "Bahrain",
  "Code": "BH",
  "Regions": {
    "BH:15": {
      "Name": "Muharraq",
      "Code": "15",
      "Metros": {},
      "CountryCode": "BH"
    },
    "BH:13": {
      "Name": "Capital",
      "Code": "13",
      "Metros": {},
      "CountryCode": "BH"
    },
    "BH:14": {
      "Name": "Southern",
      "Code": "14",
      "Metros": {},
      "CountryCode": "BH"
    },
    "BH:16": {
      "Name": "Central",
      "Code": "16",
      "Metros": {},
      "CountryCode": "BH"
    },
    "BH:17": {
      "Name": "Northern",
      "Code": "17",
      "Metros": {},
      "CountryCode": "BH"
    }
  }
}
```

curl:

```curl -X GET -H "X-Adzerk-ApiKey:<API-KEY>" -H "Content-Type=application/x-www-form-urlencoded" http://api.adzerk.net/v1/country/BH/regions?version=2```

## Update Geo-Targeting
***

This endpoint changes geo-targeting settings for a flight. 

**PUT https://api.adzerk.net/v1/flight/1234/geotargeting/12345**

### Parameters

You should submit the properties below wrapped in a 'geotargeting' object. For example, the following could be used to update a geo-targeting:

    geotargeting={
      "CountryCode":"US",
      "Region":"NC",
      "MetroCode":560,
      "IsExclude":false
    }

### Properties

See the properties in the Create section above.

### Response

The result will include the unique geo-targeting ID that can be used to update or remove the geo-targeting in the future. Here is a sample result:

    {
      "LocationId":12345,
      "FlightId":1234,
      "CountryCode":"US",
      "Region":"NC",
      "MetroCode":560,
      "IsExclude":false
    }

### curl

`curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/flight/12345/geotargeting/1234567 -d 'geotargeting={"FlightId":12345,"CountryCode":"US","Region":"NC","MetroCode":560, "IsExclude":true}'`


## Get Geo-Targeting
***

**GET https://api.adzerk.net/v1/flight/1234/geotargeting/12345**

This endpoint returns the properties for a `LocationId` and its flight.

### Parameters

No parameters are needed. As long as the URL has the geo-targeting Id and it belongs to your network, you'll receive the geo-targeting object you requested.

### Response

The result will include the unique geo-targeting ID that can be used to update or remove the geo-targeting in the future. Here is a sample result:

    {
      "LocationId":12345,
      "FlightId":1234,
      "CountryCode":"US",
      "Region":"NC",
      "MetroCode":560,
      "IsExclude":false
    }

### curl

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/flight/12345/geotargeting/1234567`

## Delete Geo-Targeting
***

**GET https://api.adzerk.net/v1/flight/1234/geotargeting/12345/delete**

This removes a geo-targeting setting (`LocationId`) from a flight.

### Parameters

No parameters are needed. 

### Response

As long as the URL has the geo-targeting Id and it belongs to your network, you'll receive the message:

`"Successfully Deleted"`

### curl

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/flight/12345/geotargeting/1234567/delete`