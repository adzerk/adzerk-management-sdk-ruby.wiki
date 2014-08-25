# Channel Site Map Endpoints

## List Channel Site Maps
***

**GET http://api.adzerk.net/v1/channelSite**

Here is the result of that call in JSON:

    {
      "TotalPages":1,
      "Items":[{
        "ChannelId":1234,
        "SiteId":3456,
        "Priority":10
      }],
      "PageNumber":1,
      "PageSize":10,
      "TotalItems":1
    }


## Create Channel Site Map
***

**POST http://api.adzerk.net/v1/channelSite**

**Parameters**

You should post the properties below wrapped in a 'channelSite' object. For example, the following could be used to create a new site:

    channelSite={
      "SiteId":2345,
      "ChannelId":1234,
      "Priority":10
    }

Properties:

**SiteId** - integer - The identification number for the [[Site Endpoints]].

**ChannelId** - integer - The identification number for the [[Channel Endpoints]].

**Priority** - integer - This is different from the [[Priority Endpoints]] It's the priority that the channel should run.

**FixedPaymentAmount** - decimal (optional) - Only use this is you know that you need it. It's specific to the Network Tools application in the Adzerk Marketplace. Sets the fixed payment amount for a site.

The result will include the unique site ID that can be used to update or remove the site in the future. Here is a sample result:

    {
      "SiteId":1234,
      "ChannelId":2345,
      "Priority":10,
    }

## Update Channel Site Map
***

**PUT http://api.adzerk.net/v1/channelSite**

**Parameters**

You should submit the properties below wrapped in a 'channelSite' object. For example, the following could be used to update a site:

    channelSite={
      "SiteId":2345,
      "ChannelId":1234,
      "Priority":10
    }

Properties:

See the properties in the Create section above.

The result will include the unique site ID that can be used to update or remove the site in the future. Here is a sample result:

    {
      "SiteId":1234,
      "ChannelId":2345,
      "Priority":10,
    }

## Get Channel Site Map
***

**GET http://api.adzerk.net/v1/channel/1234/site/2345**

**Parameters**

No parameters are needed. As long as the URL has the site Id, the channel Id, and it belongs to your network, you'll receive the object you requested.

Here is a sample result:

    {
      "SiteId":1234,
      "ChannelId":2345,
      "Priority":10,
    }

## Search for Sites in a Channel
***

**GET http://api.adzerk.net/v1/sitesInChannel/1234**

**Parameters**

No parameters are needed. As long as the URL has the Channel Id, and it belongs to your network, you'll receive the object you requested. It is an array of Site IDs for a particular Channel Id.

Here is a sample result:

    {
      "SiteIds":[1234, 3456]
    }

## Search for Channels
***

**GET http://api.adzerk.net/v1/channelsInSite/1234**

**Parameters**

No parameters are needed. As long as the URL has the Site Id, and it belongs to your network, you'll receive the object you requested. It is an array of Channel IDs for a particular Site Id.

Here is a sample result:

    {
      "ChannelIds":[1234, 3456]
    }

## Delete Channel Site Map
***

**GET http://api.adzerk.net/v1/channel/1234/site/123/delete**

**Parameters**
No parameters are needed. You'll receive either a "Successfully Deleted" message or an error message.