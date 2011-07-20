# Flight Endpoints

## List Flights
***

**GET http://api.adzerk.net/v1/flight**

Here is the result of that call in JSON:

    {
      "TotalPages":1,
      "Items":[{
        "Id":1234,
        "StartDate":"\/Date(1293858000000-0500)\/",
        "EndDate":"\/Date(1325307600000-0500)\/",
        "NoEndDate":false,
        "Price":10.00,
        "OptionType":1,
        "Impressions":10000,
        "IsUnlimited":false,
        "IsNoDuplicates":false,
        "IsFullSpeed":false,
        "Keywords":"test, test2",
        "Name":"Test",
        "IsFreqCap":false,
        "CampaignId":1234,
        "ChannelId":1234,
        "IsDeleted":false,
        "IsActive":true
      }]
    }

## Create Flight
***

**POST http://api.adzerk.net/v1/flight**

**Parameters**

You should post the properties below wrapped in a 'flight' object. For example, the following could be used to create a new flight:

    "flight":{
      "StartDate":"1/1/2011",
      "EndDate":"12/31/2011",
      "NoEndDate":false,
      "Price":10.00,
      "OptionType":1,
      "Impressions":10000,
      "IsUnlimited":false,
      "IsNoDuplicates":false,
      "IsFullSpeed":false,
      "Keywords":"test, test2",
      "Name":"Test",
      "IsFreqCap":false,
      "CampaignId":1234,
      "ChannelId":1234,
      "IsDeleted":false,
      "IsActive":true
    }

Properties:

**Name** - string - The name used to describe the campaign.



The result will include the unique flight ID that can be used to update or remove the flight in the future. Here is a sample result:

    {
      "Id":1234,
      "StartDate":"\/Date(1293858000000-0500)\/",
      "EndDate":"\/Date(1325307600000-0500)\/",
      "NoEndDate":false,
      "Price":10.00,
      "OptionType":1,
      "Impressions":10000,
      "IsUnlimited":false,
      "IsNoDuplicates":false,
      "IsFullSpeed":false,
      "Keywords":"test, test2",
      "Name":"Test",
      "IsFreqCap":false,
      "CampaignId":1234,
      "ChannelId":1234,
      "IsDeleted":false,
      "IsActive":true
    }

## Update Flight
***

**PUT http://api.adzerk.net/v1/flight/12345**

**Parameters**

You should submit the properties below wrapped in a 'flight' object. For example, the following could be used to update a flight:

    "flight":{
      "Id":1234,
      "StartDate":"1/1/2011",
      "EndDate":"12/31/2011",
      "NoEndDate":false,
      "Price":10.00,
      "OptionType":1,
      "Impressions":10000,
      "IsUnlimited":false,
      "IsNoDuplicates":false,
      "IsFullSpeed":false,
      "Keywords":"test, test2",
      "Name":"Test",
      "IsFreqCap":false,
      "CampaignId":1234,
      "ChannelId":1234,
      "IsDeleted":false,
      "IsActive":true
    }

Properties:

See the properties in the Create section above.

The result will include the unique flight ID that can be used to update or remove the flight in the future. Here is a sample result:

    {
      "Id":1234,
      "StartDate":"\/Date(1293858000000-0500)\/",
      "EndDate":"\/Date(1325307600000-0500)\/",
      "NoEndDate":false,
      "Price":10.00,
      "OptionType":1,
      "Impressions":10000,
      "IsUnlimited":false,
      "IsNoDuplicates":false,
      "IsFullSpeed":false,
      "Keywords":"test, test2",
      "Name":"Test",
      "IsFreqCap":false,
      "CampaignId":1234,
      "ChannelId":1234,
      "IsDeleted":false,
      "IsActive":true
    }

## Get Flight
***

**GET http://api.adzerk.net/v1/flight/12345**

**Parameters**

No parameters are needed. As long as the URL has the flight Id and it belongs to your network, you'll receive the flight object you requested.

The result will include the unique flight ID that can be used to update or remove the flight in the future. Here is a sample result:

    {
      "Id":1234,
      "StartDate":"\/Date(1293858000000-0500)\/",
      "EndDate":"\/Date(1325307600000-0500)\/",
      "NoEndDate":false,
      "Price":10.00,
      "OptionType":1,
      "Impressions":10000,
      "IsUnlimited":false,
      "IsNoDuplicates":false,
      "IsFullSpeed":false,
      "Keywords":"test, test2",
      "Name":"Test",
      "IsFreqCap":false,
      "CampaignId":1234,
      "ChannelId":1234,
      "IsDeleted":false,
      "IsActive":true
    }