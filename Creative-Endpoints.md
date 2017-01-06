#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#creative) for the new page.     

##Deprecated instructions

List Creatives
***

**GET https://api.adzerk.net/v1/advertiser/1234/creatives**

This returns properties of all the creatives for a given advertiser.

### Response

Here is the result of that call in JSON:

    {
        "page": 1,
        "pageSize": 10,
        "totalPages": 1,
        "totalItems": 5,
        "items": [
            {
                "Id": 123456,
                "Title": "The Great API Creative",
                "ImageName": "somelongstring.jpg",
                "Url": "https://adzerk.com",
                "Body": "",
                "AdvertiserId": 123456,
                "IsActive": true,
                "AdTypeId": 5,
                "Alt": "alt text goes here",
                "IsDeleted": false,
                "IsSync": false,
                "IsHTMLJS": true,
                "ScriptBody": "The Great API Content",
                "ImageLink": "https://somecdn.com/somelongstring.jpg",
                "Metadata": JSON object as string,
                "IsNoTrack": true,
                "IsNetworkAd": false
            },...

### Adding Pagination

You can paginate the list of creatives for a given advertiser. This is especially useful if an advertiser has more than several hundred creatives.

To paginate the creatives, use the query parameters:

- `?pageSize` = how many results to return per page
- `&page` = the current page of the results

For example, this curl command returns the first page of 50 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/flight/12345/creatives?pageSize=50```

This returns the second page of 25 items per response:

```curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' -H "Content-Type=application/x-www-form-urlencoded" 'https://api.adzerk.net/v1/flight/12345/creatives?pageSize=25&page=2'```

We will also return the `totalPages` and `totalItems` of the list.

If you do not add pagination parameters, we will return all the creatives in the advertiser.

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/advertiser/12345/creatives`


## Create Creative
***

**POST https://api.adzerk.net/v1/creative**

This creates a new creative under an advertiser. Note that you will still need to link a creative to a flight (via a creative flight map or "ad") before the creative is able to serve.

### Parameters

You should post the properties below wrapped in a 'creative' object. For example, the following could be used to create a new creative:

    creative={
      "AdvertiserId":123,
      "Body":"Test",
      "Url":"https://adzerk.com",
      "Title":"Test creative",
      "IsDeleted":false,
      "AdTypeId":1,
      "Alt":"test",
      "IsActive":true,
      "Metadata": JSON object as string,
      "ImageLink":"https://somecdn.com/somelongstring.jpg",
      "IsNoTrack":true,
      "IsNetworkAd":false
    }

### Properties

**Title** - string - A short description of the creative. **Required** 

**ImageName** - string (optional) - The file name as it's stored in our database. It's not needed to create a creative, but it will be passed back to you in the result view. If you manually enter a string in, it will result in a null string.

**Url** - string (optional) - This field is the url that you want your ad to redirect to.

**Body** - string -  This is the body text that's displayed with the "Button 1 and Text - 120px by 90px" ad. In the UI, it's referenced as "Text". If you are not using this in the creative, you can pass in an empty string: `""` **Required**

**AdvertiserId** - integer - The advertiser id. You can obtain this using the [[Advertiser endpoints]]. *Required*

**IsActive** - boolean - True or false value that indicates whether the creative is eligible to be served.

**AdTypeId** - integer - Refers to the size of the creative. These id's are specified in [[Ad Types]]. **Required** 

**Alt** - string - Alt-text, i.e. the text that's displayed when you hover over an ad.

**IsDeleted** - boolean - True or false value that indicates whether the creative is deleted.

**IsSync** - boolean - Deprecated

**IsHTMLJS** - boolean (optional) - True or false value that indicates whether or not you want to override the image with an HTML or Javascript ad. If this value is true, the ScriptBody field should have a value.

**ScriptBody** - string (optional) - If the IsHTMLJS field is provided and is true, then this field needs to be filled in with a HTML/Javascipt ad.

**Metadata** - JSON object - Adds custom metadata to your creative. Note that this should be a JSON object as a string, for example:

```json
{
  ...
  "Metadata": "{ \"foo\":1234 }"
}
```

You must urlencode the entire Metadata string to support URLs and special characters that can break the JSON object.

**ImageLink** - string - The URL of an image hosted remotely. Use if you are serving an image file without uploading it to Adzerk's CDN or calling it in the `ScriptBody`. 

**IsNoTrack** - boolean (optional) -  BETA - Indicates that a creative originating from a third-party (i.e. it uses third-party ad tags) is EFF Do Not Track compliant. Can only be used if DNT is enabled for your account. 

**IsNetworkAd** - boolean (optional) - BETA - Indicates that a creative originates from a third-party source (such as an ad network) that will serve multiple ads. If set to true, clicks from the creative will not be sorted in the Duplicate IP Address Clicks bucket in reporting. 

**SaveEmptyCreative** - boolean (optional) - If set to `true`, this allows you to save or update a creative that contains no `ScriptBody` or `Metadata`. Note that `SaveEmptyCreative` is not a database field on the creative object, but is instead an option when creating or updating creatives. This means that the `SaveEmptyCreative` parameter will always be returned as `null` once a creative has been created.

### Response

The result will include the unique creative ID that can be used to update or remove the creative in the future:

    {
      "Id":1234,
      "Title":"Test creative",
      "ImageName":"somelongstring.jpg",
      "Url":"https://adzerk.com",
      "Body":"",
      "AdvertiserId":123,
      "IsActive":true,
      "AdTypeId":1,
      "Alt":"test",
      "IsDeleted":false,
      "IsSync":false,
      "IsHTMLJS": true,
      "ScriptBody":"<a href=\"{{url}}\">Click here to redirect to Url</a>",
      "Metadata":"{\"something\":true}",
      "ImageLink":"https://somecdn.com/somelongstring.jpg",
      "IsNoTrack":true,
      "IsNetworkAd":false
    }

### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/creative -d 'creative={"AdvertiserId":12345,"Title":"Name1","ImageName":"https://filegoeshere.com","Url":"https://adzerk.com","Body":"","IsActive":true,"AdTypeId":5,"Alt":"Yo","IsHTMLJS":true,"ScriptBody":"Script Body","Metadata":"{\"something\":true}","ImageLink":"https://imagesgoeshere.jpg"}'`


## Update Creative
***

**PUT https://api.adzerk.net/v1/creative/12345**

This updates a creative with new parameters.

### Parameters

You should submit the properties below wrapped in a 'creative' object. For example, the following could be used to update a creative:

    creative={
      "Id":123
      "AdvertiserId":123,
      "Body":"Test",
      "Url":"https://adzerk.com",
      "Title":"Test creative",
      "IsDeleted":false,
      "AdTypeId":1,
      "Alt":"test",
      "IsActive":true,
      "Metadata":JSON object as string,
      "ImageLink":"https://somecdn.com/somelongstring.jpg",
      "IsNoTrack":true,
      "IsNetworkAd":false
    }
    
    
### Properties

See the properties in the Create section above.

### Response

The result will include the unique creative ID that can be used to update or remove the creative in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test creative",
      "ImageName":"somelongstring.jpg",
      "Url":"https://adzerk.com",
      "Body":"Test",
      "AdvertiserId":123,
      "IsActive":true,
      "AdTypeId":1,
      "Alt":"test",
      "IsDeleted":false,
      "IsSync":null,
      "IsHTMLJS": false,
      "Metadata":JSON object as string,
      "ImageLink":"https://somecdn.com/somelongstring.jpg",
      "IsNoTrack":true,
      "IsNetworkAd":false
    }

### curl

`curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/creative/12345 -d 'creative={"Id":12345,"AdvertiserId":12345,"Title":"The Great API Creative","Url":"https://www.adzerk.com","Body":"\"\"","IsActive":true,"AdTypeId":5,"Alt":"New alt tag"}'`

## Get Creative
***

**GET https://api.adzerk.net/v1/creative/12345**

This returns the properties for a specific creative.

### Parameters

No parameters are needed. As long as the URL has the creative Id and it belongs to your network, you'll receive the creative object you requested.

### Response

The result will include the unique creative ID that can be used to update or remove the creative in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test creative",
      "ImageName":"somelongstring.jpg",
      "Url":"https://adzerk.com",
      "Body":"Test",
      "AdvertiserId":123,
      "IsActive":true,
      "AdTypeId":1,
      "Alt":"test",
      "IsDeleted":false,
      "IsSync":null,
      "IsHTMLJS":true,
      "ScriptBody": "The Great API Content",
      "Metadata":JSON object as string,
      "ImageLink":"https://somecdn.com/somelongstring.jpg",
      "IsNoTrack":true,
      "IsNetworkAd":false
    }

### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" https://api.adzerk.net/v1/creative/123456`
