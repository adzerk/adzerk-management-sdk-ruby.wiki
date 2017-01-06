#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#channel) for the new page.     

##Deprecated instructions

List Channels
***

**GET https://api.adzerk.net/v1/channel**

This returns a list of all channels in your network. 

### Response

Here is the result of that call in JSON:

    {
       "page": 1,
       "pageSize": 10,
       "totalPages": 1,
       "totalItems": 9,
       "items": [
           {
               "Id": 1234,
               "Title": "All Sites",
               "Commission": 0,
               "Engine": "CPM",
               "CPM": 0,
               "AdTypes": [
                   4,
                   5,
                   6,
                   9,
                   13
               ],
               "IsDeleted": false,
               "CustomTargeting":""
           },...
     }

### Adding Pagination

You can paginate the list of channels.To paginate the channels, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/channel?pageSize=50```

This returns the second page of 25 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" 'https://api.adzerk.net/v1/flight/12345/channel?pageSize=25&page=2'```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the channels in your network.

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/channel`


## Create Channel
***

**POST https://api.adzerk.net/v1/channel**

This adds a new channel to your network. By default, an `All Sites` channel is created with your network, which cannot be deleted.

### Parameters

You should post the properties below wrapped in a 'channel' object. For example, the following could be used to create a new channel:

    channel={
      "Title":"Test Channel",
      "Commission":0,
      "Engine":"CPM",
      "Keywords":"test, another test",
      "CPM":10.00,
      "AdTypes":[0,1,2,3,4]
      "CustomTargeting":"\"something\" = true"
    }

### Properties

**Title** - string - The title of the channel. **Required**

**Commission** - integer - Deprecated.

**Engine** - string - Deprecated. **Required. Set value to 0.**

**Keywords** - string - The keywords that you want to target with this channel. Separate with commas.

**CPM** - float or decimal - Deprecated. **Required. Set value to 0.**

**AdTypes** - array of integers - **Required** The type of ads you want this channel to use. Here are example adTypeIds using IAB standard sizes: 

    (1) Button 1 and Text - 120px by 90px
    (2) Button 1 - 120px by 90px
    (3) Full Banner - 468px by 60px
    (4) Leaderboard - 728px by 90px
    (5) Medium Rectangle - 300px by 250px
    (6) Wide Skycraper - 160px by 600px
    (7) Skyscraper - 120px by 600px
    (8) 3:1 Rectangle - 300px by 100px
    (9) Rectangle - 180px by 150px
    (10) Large Rectangle - 336px by 280px
    (11) Vertical Rectangle - 240px by 400px
    (12) Half Banner - 234px by 60px
    (13) Micro Bar - 88px by 31px
    (14) Button 2 - 120px by 60px
    (15) Vertical Banner - 120px by 240px
    (16) Square Button - 125px by 125px
    (17) 220x250 - 220px by 250px
    (18) 250x250 - 250px by 250px
    (19) 250x90 - 250px by 90px
    (20) Static Text Link - 0px by 0px
    (21) 200x90 - 200px by 90px
    (22) Mobile: 300x50 - 300px by 50px
    (23) Mobile: 320x50 - 320px by 50px
    (24) Mobile: 320x480 - 320px by 480px
    (25) 185x185 - 185px by 185px
    (26) Wide Strip - 620px by 45px
    (27) Half Island - 300px by 125px
    (28) 850x250 - 850px by 250px

**Custom Targeting** - string - A Zerkel query that filters all requests eligible to serve to the channel.

### Response

The result will include the unique channel ID that can be used to update or remove the channel in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test Channel",
      "Commission":0,
      "Engine":"CPM",
      "Keywords":"test, another test",
      "CPM":10.00,
      "AdTypes":[0,1,2,3,4],
      "IsDeleted":false,
      "CustomTargeting":"\"something\" = true"
    }

### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/channel -d 'channel={"Title":"Test channel","Engine":"0","AdTypes":[5]}'`


## Update Channel
***

**PUT https://api.adzerk.net/v1/channel/12345**

This sets a pre-existing channel with new properties.

### Parameters

You should submit the properties below wrapped in a 'channel' object. For example, the following could be used to update a channel:

    channel={
      "Id":1234,
      "Title":"Test Channel",
      "Commission":0,
      "Engine":"CPM",
      "Keywords":"test, another test",
      "CPM":10.00,
      "AdTypes":[0,1,2,3,4]
    }

### Properties

See the properties in the Create section above.

### Response

The result will include the unique channel ID that can be used to update or remove the channel in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test Channel",
      "Commission":0,
      "Engine":"CPM",
      "Keywords":"test, another test",
      "CPM":10.00,
      "AdTypes":[0,1,2,3,4]
      "IsDeleted": false,
      "CustomTargeting": null
    }

### curl

`curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/channel/12345 -d 'channel={"Id":19882,"Title":"New Channel Name","Engine":"0","AdTypes":[5]}'`


## Get Channel
***

**GET https://api.adzerk.net/v1/channel/12345**

This returns the properties for a given channelId.

### Parameters

No parameters are needed. As long as the URL has the channel Id and it belongs to your network, you'll receive the channel object you requested.

### Response

The result will include the unique channel ID that can be used to update or remove the channel in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test Channel",
      "Commission":0,
      "Engine":"CPM",
      "Keywords":"test, another test",
      "CPM":10.00,
      "AdTypes":[0,1,2,3,4]
      "IsDeleted": false,
      "CustomTargeting": null
    }

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/channel/19882`


## Delete Channel
***

This removes a channel from your network. 

**GET https://api.adzerk.net/v1/channel/12345/delete**

### Parameters

No parameters are needed. 

### Response 

As long as the URL has the channel Id and it belongs to your network, you'll receive the message:

`"Successfully deleted"`

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/channel/12345/delete`

## Get Priorities for a Channel
***

This lists all the priorities for a given channel.  Check out the [[Priority Endpoints|Priority Endpoint]] for more information on priorities.

**GET https://api.adzerk.net/v1/channel/12345/priorities**

### Parameters

No parameters, aside from the channel id in the url.

### Response


```
[
    {
        "Id": 12345,
        "Name": "Sponsorship",
        "ChannelId": 12345,
        "Weight": 1,
        "IsDeleted": false,
        "SelectionAlgorithm": 1
    },...
]
```

### Properties

**Weight** - integer - The ranking of a priority within a channel. Priorities with lower numbers will be given the first chance to serve. Range is from 1 to 100. 

**SelectionAlgorithm** - integer - Determines how ads in a priority are chosen by the ad serving engine. Can only be set at the time of priority creation and cannot be changed. Values:

    (0) Lottery (also represented as null)
    (1) Auction
    (2) Ad Chain Ordered
    (3) Ad Chain Optimized
    (4) Lottery With Outbid

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/channel/12345/priorities`