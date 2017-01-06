#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#site) for the new page.     

##Deprecated instructions

List Sites
***

**GET https://api.adzerk.net/v1/site**

This endpoint returns a list of all the sites in your network.

Here is the result of that call in JSON:

    {
        "page": 1,
        "pageSize": 10,
        "totalPages": 2,
        "totalItems": 14,
        "items": [
            {
                "Id": 12345,
                "Title": "My Site",
                "Url": "http://www.adzerk.com",
                "PublisherAccountId": 123,
                "IsDeleted": false
            },...


### Adding Pagination

You can paginate the list of sites. This is especially useful if your network has several hundred sites.

To paginate the sites, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/site?pageSize=50```

This returns the second page of 25 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" 'https://api.adzerk.net/v1/site?pageSize=25&page=2'```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the sites in your network.

### curl:

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/site`


## Create Site
***

**POST https://api.adzerk.net/v1/site**

This adds a new site to your network. 

### Parameters

You should post the properties below wrapped in a 'site' object. For example, the following could be used to create a new site:

    site={
      "Url":"http://www.adzerk.com",
      "Title":"Test Site"
    }

### Properties

**Title** - string - The name used to describe the site. **Required**

**Url** - string - The address link to the new site. Must be in the format `https://path of URL`. **Required**

**PublisherAccountId** - integer - (Deprecated) - The Id for the publisher account you want linked to this site. This field is optional. Only set it if you know for certain what publisher account should be linked. It can be obtained using the Publisher endpoints. If you try to set the id to a publisher account not linked to your network, it will not be set.

### Response

The result will include the unique site ID that can be used to update or remove the site in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test Site",
      "Url":"http://www.adzerk.com",
      "PublisherAccountId":123,
      "IsDeleted":false
    }

### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/site -d 'Site={"Title":"Adzerk","URL":"https://adzerk.com"}'`


## Update Site
***

**PUT https://api.adzerk.net/v1/site/12345**

This updates a site with a new URL and/or title. You can also set `"IsDeleted":true` to delete a site.

### Parameters

You should submit the properties below wrapped in a 'site' object. For example, the following could be used to update a site:

    site={
      "Id":12345,
      "Url":"http://www.adzerk.com",
      "Title":"Test Site",
      "IsDeleted:false
    }

### Properties

See the properties in the Create section above.

### Response

The result will include the unique site ID that can be used to update or remove the site in the future. Here is a sample result:

    {
      "Id":12345,
      "Title":"Test Site",
      "Url":"http://www.adzerk.com",
      "PublisherAccountId":123
    }

If you delete a site, we will return the object:

`{"message":"This site has been deleted."}`. 

### curl

`curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/site/12345 -d 'Site={"Id":12345,"Url":"http://www.adzerk.com","Title":"New Title","IsDeleted":"false"}'`

## Get Site
***

**GET https://api.adzerk.net/v1/site/12345**

This returns the properties of a single site.

### Parameters

No parameters are needed. As long as the URL has the site Id and it belongs to your network, you'll receive the site object you requested.

### Response

The result will include the unique site ID that can be used to update or remove the site in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test Site",
      "Url":"http://www.adzerk.com",
      "PublisherAccountId":123
    }

### curl

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/site/12345`