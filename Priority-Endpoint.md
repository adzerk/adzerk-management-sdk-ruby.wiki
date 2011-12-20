# Priority Endpoint

## List Priorities
***

**GET http://api.adzerk.net/v1/priority**

Here is the result of that call in JSON:

    {
      "TotalPages":1,
      "Items":[{
        "Id":1234,
        "Name":"High Priority",
        "ChannelId":1234,
        "Weight":10
        "IsDeleted":false
      }]
    }

## Create Priority
***

**POST http://api.adzerk.net/v1/priority**

**Parameters**

You should post the properties below wrapped in a 'priority' object. For example, the following could be used to create a new priority:

    "priority":{
      "Name":"High Priority",
      "ChannelId":1234,
      "Weight":10
      "IsDeleted":false
    }

Properties:

**Name** - string - The name used to describe the flight.

**ChannelId** - integer - The id of the channel you want to use. Can be accessed via the [[Channel Endpoints]]. 

**Weight** - integer - How hi of a priority you want this to be ranked.

**IsDeleted** - boolean - Indicates that the priority is deleted.


The result will include the unique flight ID that can be used to update or remove the flight in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"High Priority",
      "ChannelId":1234,
      "Weight":10
      "IsDeleted":false
    }


## Update Priority
***

**PUT http://api.adzerk.net/v1/priority/12345**

**Parameters**

You should submit the properties below wrapped in a 'priority' object. For example, the following could be used to update a priority:

    "priority":{
      "Id":12345
      "Name":"High Priority",
      "ChannelId":1234,
      "Weight":10
      "IsDeleted":false
    }

Properties:

See the properties in the Create section above.

The result will include the unique priority ID that can be used to update or remove the priority in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"High Priority",
      "ChannelId":1234,
      "Weight":10
      "IsDeleted":false
    }


## Get Priority
***

**GET http://api.adzerk.net/v1/priority/12345**

**Parameters**

No parameters are needed. As long as the URL has the priority Id and it belongs to your network, you'll receive the priority object you requested.

The result will include the unique priority ID that can be used to update or remove the priority in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"High Priority",
      "ChannelId":1234,
      "Weight":10
      "IsDeleted":false
    }
