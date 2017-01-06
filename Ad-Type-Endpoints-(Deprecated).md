We have updated our documentation portal! Click [here](http://dev.adzerk.com/reference#ad-type) for the new article.

**Deprecated Instructions**

# Ad Type Endpoints

## List Ad Types (Network)
***

**GET https://api.adzerk.net/v1/adtypes**

This will list out all of the ad types available to your network.  

### Response

Here is a sample result:

    {
      "page": 1,
      "pageSize": 10,
      "totalPages": 1,
      "totalItems": 7,
      "items": [
        {
          "Id": 1,
          "Height": 90,
          "Width": 120,
          "Name": "Button 1 and Text"
        },
        {
          "Id": 2,
          "Height": 90,
          "Width": 120,
          "Name": "Button 1"
        },
        {
          "Id": 3,
          "Height": 60,
          "Width": 468,
          "Name": "Full Banner"
        },
        {
          "Id": 4,
          "Height": 90,
          "Width": 728,
          "Name": "Leaderboard"
        },
        {
          "Id": 5,
          "Height": 250,
          "Width": 300,
          "Name": "Medium Rectangle"
        },
        {
          "Id": 6,
          "Height": 600,
          "Width": 160,
          "Name": "Wide Skyscraper"
        },
        {
          "Id": 7,
          "Height": 600,
          "Width": 120,
          "Name": "Skyscraper"
        }
      ]
    }

### Adding Pagination

You can paginate the list of ad types. To paginate the ad types, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/adtypes?pageSize=50```

This returns the second page of 25 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" 'https://api.adzerk.net/v1/adtypes?pageSize=25&page=2'```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the ad types in your network.


### curl

```curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/adtypes```

### Ruby client

```ruby
result = client.ad_types.list
```

## List Ad Types (Channel)
***

**GET https://api.adzerk.net/v1/channel/1234/adtypes**

This will list out all of the ad types that are enabled for a specific channel.  

### Response

The result will have the same format as the Network List:

    {
      "page": 1,
      "pageSize": 10,
      "totalPages": 1,
      "totalItems": 3,
      "items": [
        {
          "Id": 1,
          "Height": 90,
          "Width": 120,
          "Name": "Button 1 and Text"
        },
        {
          "Id": 2,
          "Height": 90,
          "Width": 120,
          "Name": "Button 1"
        },
        {
          "Id": 3,
          "Height": 60,
          "Width": 468,
          "Name": "Full Banner"
        }
      ]
    }

### Adding Pagination

You can paginate the list of ad types in a channel. To paginate the ad types, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/channel/1234/adtypes?pageSize=50```

This returns the second page of 25 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" 'https://api.adzerk.net/v1/channel/1234/adtypes?pageSize=25&page=2'```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the ad types in your channel.

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/channel/1234/adtypes`


### Ruby client

```ruby
result = client.ad_types.list(channel_id)
```

## Create Ad Type (Network)
***

**POST https://api.adzerk.net/v1/adtypes**

### Parameters

This will create an ad type at the network level.  That means it will be available to enable on any channel. You should post the properties below wrapped in an 'adtype' object.  If the ad type already exists, it will return the existing ad type. [This list](httpss://github.com/adzerk/adzerk-api/wiki/Ad-Types) shows adTypeIDs for standard IAB types.

For example, the following could be used to create a new ad type:

    adtype={
      "Width":"100",
      "Height":"100"
    }

### Properties:

**Width** - integer - The width, in pixels, of the ad type

**Height** - integer - The height, in pixels, of the ad type

**Name** - string (read-only) - IAB ad types will have specific names such as Leaderboard or Skyscraper.  Any other/custom sized will default to _width_ x _height_

### Response

Here is a sample result:

    {
      "Id":123
      "Width":100,
      "Height":100
      "Name":"100 x 100"
    }

### curl:

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/adtypes -d "adtype={"Width":300,"Height":250}"`


### Ruby client

```ruby
result = client.ad_types.create({
  :width  => 300
  :height => 250
  :name   => "Medium Rectangle"
})
```

## Create Ad Type (Channel)
***

**POST https://api.adzerk.net/v1/channel/1234/adtype**

The parameters are exactly the same as the Network Create.  This request will create the Ad Type at the Network level if necessary, and enable it for the channel specified.

### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/channel/1234/adtype -d "adtype={"Width":300,"Height":250}"`


### Ruby client

```ruby
result = client.ad_types.create({
  :width  => 300
  :height => 250
  :name   => "Medium Rectangle"
}, channel_id)
```

## Delete Ad Type (Network)
***

**GET https://api.adzerk.net/v1/adtypes/123/delete**

### Parameters
This will remove an ad type from your network.  Any channels with the ad type enabled will no longer have it.  You will get a "Successfully Deleted" message or a "No Record to Delete" message if nothing was deleted.

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/adtypes/123/delete`

### Ruby client

```ruby
result = client.ad_types.delete(ad_type_id)
```

## Delete Ad Type (Channel)
***

**GET https://api.adzerk.net/v1/channel/1234/adtypes/123/delete**

### Parameters
This will remove an ad type from the specified channel.  You will get a "Successfully Deleted" message or a "No Record to Delete" message if nothing was deleted.

### curl:

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/channel/1234/adtypes/123/delete`

### Ruby client

```ruby
result = client.ad_types.delete(ad_type_id, channel_id)
```