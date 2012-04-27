# Zone Endpoints

## List Zones
***

**GET http://api.adzerk.net/v1/zone**

Here is the result of that call in JSON:

    

    {
      "PageNumber":1,
      "PageSize":10,
      "TotalPages":1,
      "TotalItems":1,
      "Items":[{
        "Id"=>1234, 
        "StartDate"=>"/Date(1293858000000-0500)/", 
        "EndDate"=>"/Date(1325307600000-0500)/", 
        "Price"=>10.0, 
        "OptionType"=>1, 
        "Impressions"=>10000, 
        "IsUnlimited"=>false, 
        "IsNoDuplicates"=>false, 
        "IsFullSpeed"=>false, 
        "Keywords"=>"test", 
        "Name"=>"Test flight", 
        "CampaignId"=>1234, 
        "PriorityId"=>123, 
        "IsDeleted"=>false, 
        "IsActive"=>true, 
        "FreqCap"=>0, 
        "FreqCapDuration"=>0, 
        "FreqCapType"=>0
      }]
    }

## Create Zone
***

**POST http://api.adzerk.net/v1/zone**

**Parameters**

You should post the properties below wrapped in a 'zone' object. For example, the following could be used to create a new zone:

    "zone":{
      "Name":"Test zone",
      "SiteId":123
    }

Properties:

**Name** - string - The name used to describe the zone.

**SiteId** - string - The ID of the site that can be created using [[Site Endpoints]].

**IsDeleted** - boolean (optional) - Indicates whether the zone is deleted.

The result will include the unique zone ID that can be used to update or remove the zone in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"Test zone",
      "SiteId":1234,
      "IsDeleted":false
    }

## Update Zone
***

**PUT http://api.adzerk.net/v1/zone/12345**

**Parameters**

You should submit the properties below wrapped in a 'zone' object. Be sure to include the Id parameter. For example, the following could be used to update a zone:

    "zone":{
      "Id":1234,
      "Name":"Test zone",
      "SiteId":123
    }

Properties:

See the properties in the Create section above.

The result will include the unique zone ID that can be used to update or remove the zone in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"Test zone",
      "SiteId":1234,
      "IsDeleted":false
    }

## Get Zone
***

**GET http://api.adzerk.net/v1/zone/12345**

**Parameters**

No parameters are needed. As long as the URL has the zone Id and it belongs to your network, you'll receive the zone object you requested.

The result will include the unique zone ID that can be used to update or remove the zone in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"Test zone",
      "SiteId":1234,
      "IsDeleted":false
    }
