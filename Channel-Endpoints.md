# Channel Endpoints

## List Channels
***

**GET http://api.adzerk.net/v1/channel**

Here is the result of that call in JSON:

    {
      "TotalPages":1,
      "Items":[{
        "CPM":1.0,
        "AdTypes":[2,3,6,8,9,24],
        "Engine":"CPM",
        "Commission":0,
        "Title":"Test Channel",
        "Id":1127
      }]
    }


## Create Channel
***

**POST http://api.adzerk.net/v1/channel**

**Parameters**

You should post the properties below wrapped in a 'channel' object. For example, the following could be used to create a new channel:

    channel={
      "Title":"Test Channel",
      "Commission":0,
      "Engine":"CPM",
      "Keywords":"test, another test",
      "CPM":10.00,
      "AdTypes":[0,1,2,3,4]
    }

Properties:

**Title** - string - The title of the channel.

**Commission** - integer - The commission that you intend to give to publishers for this channel.

**Engine** - string - The type of engine you want to run. Should either use "CPM", "CPI", or "FIXED".

**Keywords** - string - The keywords that you want to target with this channel. Separate with commas.

**CPM** - float or decimal - The price per thousand impressions.

**AdTypes** - array of integers - The type of ads you want this channel to use. The integer for each ad is mapped as follows:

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



The result will include the unique channel ID that can be used to update or remove the channel in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test Channel",
      "Commission":0,
      "Engine":"CPM",
      "Keywords":"test, another test",
      "CPM":10.00,
      "AdTypes":[0,1,2,3,4]
    }

## Update Channel
***

**PUT http://api.adzerk.net/v1/channel/12345**

**Parameters**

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

Properties:

See the properties in the Create section above.

The result will include the unique channel ID that can be used to update or remove the channel in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test Channel",
      "Commission":0,
      "Engine":"CPM",
      "Keywords":"test, another test",
      "CPM":10.00,
      "AdTypes":[0,1,2,3,4]
    }

## Get Channel
***

**GET http://api.adzerk.net/v1/channel/12345**

**Parameters**

No parameters are needed. As long as the URL has the channel Id and it belongs to your network, you'll receive the channel object you requested.

The result will include the unique channel ID that can be used to update or remove the channel in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test Channel",
      "Commission":0,
      "Engine":"CPM",
      "Keywords":"test, another test",
      "CPM":10.00,
      "AdTypes":[0,1,2,3,4]
    }

## Delete Channel
***

**GET http://api.adzerk.net/v1/channel/12345/delete**

**Parameters**

No parameters are needed. As long as the URL has the channel Id and it belongs to your network, you'll receive a "Successfully deleted" message.

## Get Channel Priorities
***

**GET http://api.adzerk.net/v1/channel/12345/priorities**

**Parameters**

No parameters, aside from the channel id in the url.

**Sample Result**


```
[
  {
    "Id": 321,
    "Name": "High Priority",
    "ChannelId": 12345,
    "Weight": 1,
    "IsDeleted": false
  },
  {
    "Id": 322,
    "Name": "Low Priority",
    "ChannelId": 12345,
    "Weight": 10,
    "IsDeleted": false
  }
]
```