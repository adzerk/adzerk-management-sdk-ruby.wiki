#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#zone) for the new page.     

##Deprecated instructions

List Zones
***

**GET https://api.adzerk.net/v1/zone**

This returns a list of all the zones in your network. 

### Response

Here is the result of that call in JSON:
    
    {  
        "page":1,
        "pageSize":10,
        "totalPages":1,
        "totalItems":4,
        "items":[  
            {  
                "Id":12345,
                "Name":"This is a Network Zone",
                "IsDeleted":false
            },
            {  
                "Id":12346,
                "Name":"This is a Site Zone",
                "SiteId":1234,
                "IsDeleted":false
            },...

### Adding Pagination

You can paginate the list of zones. To paginate the zones, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/flight/12345/zone?pageSize=50```

This returns the second page of 25 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" 'https://api.adzerk.net/v1/flight/12345/zone?pageSize=25&page=2'```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the zones in the network.


### curl

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/zone`


## Create Zone
***

**POST https://api.adzerk.net/v1/zone**

This adds a new zone to your network. You can choose to create a zone as either a Site Zone (used by only a single site) or a Network Zone (available to any site in your network.) 

### Parameters

You should post the properties below wrapped in a 'zone' object. For example, the following could be used to create a new zone:

    zone={
      "Name":"Test zone",
      "SiteId":123
    }

### Properties

**Name** - string - The name used to describe the zone. *Required*

**SiteId** - string - The ID of the site that can be created using [[Site Endpoints]]. To create a network zone, do not include a SiteId. 

**IsDeleted** - boolean (optional) - Indicates whether the zone is deleted.

### Response

The result will include the unique zone ID that can be used to update or remove the zone in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"Test zone",
      "SiteId":1234,
      "IsDeleted":false
    }

### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/zone -d 'zone={"Name":"Test zone","SiteId":1234}'`

## Update Zone
***

**PUT https://api.adzerk.net/v1/zone/12345**

This endpoint can change the name of the zone or the SiteId is it targeted to. It can also be used to delete the zone.

### Parameters

You should submit the properties below wrapped in a 'zone' object. Be sure to include the Id parameter. For example, the following could be used to update a zone:

    zone={
      "Id":1234,
      "Name":"Test zone",
      "SiteId":123
    }

### Properties

See the properties in the Create section above.

### Response

The result will include the unique zone ID that can be used to update or remove the zone in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"Test zone",
      "SiteId":1234,
      "IsDeleted":false
    }

### curl

Changing a Zone Name

`curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/zone/1234 -d 'zone={ "Id":1234, "Name":"Test zone", "SiteId":123}'`

Deleting a Zone

`curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/zone/1234 -d 'zone={"IsDeleted":true}'`  


## Get Zone
***

**GET https://api.adzerk.net/v1/zone/12345**

This returns the properties for a specific zone.

### Parameters

No parameters are needed. As long as the URL has the zone Id and it belongs to your network, you'll receive the zone object you requested.

### Response

The result will include the unique zone ID that can be used to update or remove the zone in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"Test zone",
      "SiteId":1234,
      "IsDeleted":false
    }

### curl

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/zone/1234`

