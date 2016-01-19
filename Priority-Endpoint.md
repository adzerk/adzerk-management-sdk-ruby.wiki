# Priority Endpoint

Priorities belong to a channel. They determine the order of flights the ad engine attempts to serve, as well as the ad selection mechanism for the flight.


## List Priorities
***

**GET http://api.adzerk.net/v1/priority**

This lists all the priorities in your network, along with the channel ID the priorities belong to.

Here is the result of that call in JSON:

    {
        "page": 1,
        "pageSize": 10,
        "totalPages": 5,
        "totalItems": 46,
        "items": [
            {
                "Id": 1234,
                "Name": "High Priority",
                "ChannelId": 1234,
                "Weight": 1,
                "IsDeleted": false
            },...

curl:

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' http://api.adzerk.net/v1/priority`

## Create Priority
***

**POST http://api.adzerk.net/v1/priority**

This adds a new priority to a channel.

**Parameters**

You should post the properties below wrapped in a 'priority' object. For example, the following could be used to create a new priority:

    priority={
      "Name":"High Priority",
      "ChannelId":1234,
      "Weight":10,
      "IsDeleted":false,
      "SelectionAlgorithm": 1,
      "IsSecondPricing": true,
      "FloorPrice": 1
    }

Properties:

**Name** - string - The name used to describe the flight. **Required**

**ChannelId** - integer - The id of the channel you want to use. Can be accessed via the [[Channel Endpoints]]. **Required**

**Weight** - integer - The priority order within the channel. 1-100, 1 is highest priority. **Required** 

**IsDeleted** - boolean - Indicates that the priority is deleted.

**SelectionAlgorithm** - integer - default 0 - Choose which selector the ad engines use to select an ad from this priority.  **Note**: This may only be set on creation, and this field cannot be updated. **Required**

Check out our [Knowledge Base](http://help.adzerk.com/hc/en-us/articles/203330075-Adding-Priorities) for more on the selection process.

    0 Lottery
    1 Auction
    2 Adchain Ordered
    3 Adchain Optimized

**IsSecondPricing** - boolean (optional) - BETA - Indicates that the flight uses the second-price auction model. This can only be set to `true` for an Auction-type `SelectionMethod`: 1 or 3.

**FloorPrice** - float (optional) - Sets a floor price for second-price auction priority. If `FloorPrice` is not set and `IsSecondPricing` is false, it will be set to `null`. If `FloorPrice` is not set and `IsSecondPricing` is true, it will be set to $0.01.

**IsKeywordOptimized** - boolean (optional) - Choose whether the priority is optimized for responding to large numbers of keyword requests. **Note**: This may only be set on creation, and this field cannot be updated. 

The result will include the unique flight ID that can be used to update or remove the flight in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"High Priority",
      "ChannelId":1234,
      "Weight":10,
      "IsDeleted":false,
      "SelectionAlgorithm": 0,
      "IsKeywordOptimized":true
    }

curl:

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' http://api.adzerk.net/v1/priority -d 'priority={"Name":"Fun Priority","ChannelId":1234,"Weight":10,"IsDeleted":"false","SelectionAlgorithm":3}'`

## Update Priority
***

**PUT http://api.adzerk.net/v1/priority/12345**

This updates a priority with new properties.

**Parameters**

You should submit the properties below wrapped in a 'priority' object. For example, the following could be used to update a priority:

    priority={
      "Id":12345
      "Name":"High Priority",
      "ChannelId":1234,
      "Weight":10,
      "IsDeleted":false
    }

Properties:

**Note**: SelectionAlgorithm cannot be updated after the priority is created

See the properties in the Create section above.

The result will include the unique priority ID that can be used to update or remove the priority in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"High Priority",
      "ChannelId":1234,
      "Weight":10,
      "IsDeleted":false,
      "SelectionAlgorithm": 0
    }

curl:

`curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' http://api.adzerk.net/v1/priority/12345 -d 'priority={"Name":"Fun Priority","ChannelId":12345,"Weight":11,"IsDeleted":"false"}'`

## Get Priority
***

**GET http://api.adzerk.net/v1/priority/12345**

This returns properties for a specific priority.

**Parameters**

No parameters are needed. As long as the URL has the priority Id and it belongs to your network, you'll receive the priority object you requested.

The result will include the unique priority ID that can be used to update or remove the priority in the future. Here is a sample result:

    {
      "Id":1234,
      "Name":"High Priority",
      "ChannelId":1234,
      "Weight":10,
      "IsDeleted":false,
      "SelectionAlgorithm": 0,
      "IsSecondPricing":null,
      "FloorPrice":null
    }

curl:
`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' http://api.adzerk.net/v1/priority/12345` 


## Delete Priority
***

**GET http://api.adzerk.net/v1/priority/12345/delete**

This removes a priority from the channel.

**Parameters**
None. 

This will return the message:

`"Successfully deleted"`

**Note**: Deleting a priority will cause all ads in the priority to stop serving.

curl:

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' http://api.adzerk.net/v1/priority/12345/delete` 
