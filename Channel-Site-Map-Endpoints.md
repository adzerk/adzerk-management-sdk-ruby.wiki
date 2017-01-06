#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#channel-site-map) for the new page.     

##Deprecated instructions

List Channel Site Maps
***

**GET https://api.adzerk.net/v1/channelSite**

Returns a list of all channel site maps (associations between a site and channels) in your account. 

### Response

Here is the result of that call in JSON:

    {
        "page": 1,
        "pageSize": 10,
        "totalPages": 5,
        "totalItems": 42,
        "items": [
            {
                "SiteId": 12345,
                "ChannelId": 1234,
                "Priority": 10
            },...
    }

### Adding Pagination

You can paginate the list of channel site maps. To paginate channel site maps, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/flight/12345/creatives?pageSize=50```

This returns the second page of 25 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" 'https://api.adzerk.net/v1/flight/12345/creatives?pageSize=25&page=2'```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the channel site maps in your network.


### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/channelSite`


## Create Channel Site Map
***

**POST https://api.adzerk.net/v1/channelSite**

Creating a channel site map links a site to a channel, which makes ads that have been targeted to a channel eligible to serve to the site. 

### Parameters

You should post the properties below wrapped in a 'channelSite' object. For example, the following could be used to create a new site:

    channelSite={
      "SiteId":2345,
      "ChannelId":1234,
      "Priority":10
    }

### Properties

**SiteId** - integer - The identification number for the [[Site Endpoints]].

**ChannelId** - integer - The identification number for the [[Channel Endpoints]].

**Priority** - integer - Also known as **affinity**. This is different from the [[Priority Endpoint]]. When a site belongs to multiple channels, this priority sets which channel should be requested first.

**FixedPaymentAmount** - decimal - Deprecated

### Response

Here is a sample result:

    {
      "SiteId":1234,
      "ChannelId":2345,
      "FixedPaymentAmount":null,
      "Priority":10,
    }

### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' api.adzerk.net/v1/channelSite -d 'channelSite={"SiteId":123456,"ChannelId":12345,"Priority":5}'`


## Update Channel Site Map
***

**PUT https://api.adzerk.net/v1/channelSite**

This is used to update a channel site map with a new priority.

### Parameters

You should submit the properties below wrapped in a 'channelSite' object. For example, the following could be used to update a site:

    channelSite={
      "SiteId":2345,
      "ChannelId":1234,
      "Priority":10
    }

### Properties

See the properties in the Create section above.

### Response

Here is a sample result:

    {
      "SiteId":1234,
      "ChannelId":2345,
      "FixedPaymentAmount":null,
      "Priority":10,
    }

### curl

`curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' api.adzerk.net/v1/channelSite -d 'channelSite={"SiteId":123456,"ChannelId":12345,"Priority":6}'`


## Get Channel Site Map
***

**GET https://api.adzerk.net/v1/channel/1234/site/2345**

Returns the channel site map for a specific siteId and channelId.

### Parameters

No parameters are needed. As long as the URL has the siteId, the channelId, and it belongs to your network, you'll receive the object you requested.

### Response

Here is a sample result:

    {
      "SiteId":1234,
      "ChannelId":2345,
      "FixedPaymentAmount":null,
      "Priority":10,
    }

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/channel/12345/site/123456`


## List Sites in a Channel
***

**GET https://api.adzerk.net/v1/sitesInChannel/1234**

This returns all SiteIds associated with a given Channel.

### Parameters

No parameters are needed. As long as the URL has the Channel Id, and it belongs to your network, you'll receive the object you requested. It is an array of Site IDs for a particular Channel Id.

### Response

Here is a sample result:

    {
      "SiteIds":[1234, 3456]
    }

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/sitesInChannel/12345`

## List Channels for a Site
***

**GET https://api.adzerk.net/v1/channelsInSite/1234**

This returns all ChannelIds associated with a given Site.

### Parameters

No parameters are needed. As long as the URL has the Site Id, and it belongs to your network, you'll receive the object you requested. It is an array of Channel IDs for a particular Site Id.

### Response

Here is a sample result:

    {
      "ChannelIds":[1234, 3456]
    }

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/channelsInSite/123456`

## Delete Channel Site Map
***

**GET https://api.adzerk.net/v1/channel/1234/site/123/delete**

This removes the association of a site and channel.

### Parameters

No parameters are needed. 

### Response

You'll receive the message:

`"Successfully deleted."`

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/channel/12345/site/123456/delete`