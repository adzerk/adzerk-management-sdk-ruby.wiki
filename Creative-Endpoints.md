# Creative Endpoints

## List Creatives
***

**GET http://api.adzerk.net/v1/advertiser/1234/creative**

Here is the result of that call in JSON:

    {
      "TotalPages":1,
      "Items":[{
        "AdvertiserId":123,
        "Body":"Test",
        "SiteId":123,
        "Url":"http://test.com/",
        "Title":"Test",
        "IsSync":false,
        "Id":1234,
        "IsDeleted":false,
        "AdTypeId":2,
        "Alt":"Test",
        "IsActive":true,
        "ImageName":"longstring.jpg"
      }]
    }

## Create Creative
***

**POST http://api.adzerk.net/v1/creative**

**Parameters**

You should post the properties below wrapped in a 'creative' object. For example, the following could be used to create a new creative:

    "creative":{
      "AdvertiserId":123,
      "Body":"Test",
      "SiteId":1234,
      "Url":"http://adzerk.com",
      "Title":"Test creative",
      "IsSync":false,
      "IsDeleted":false,
      "AdTypeId":1,
      "Alt":"test",
      "IsActive":true,
      "ImageName":"longstring.jpg"
    }

Properties:

**Title** - string - A short description of the creative.

**ImageName** - string - The file name as it's stored in our database. If you use this endpoint without posting using multipart, then this will result in a null value. You can always upload a creative via the management application if you can't get this working.

**Url** - string (optional) - This field is the url that you want your ad to redirect to.

**Body** - string - This field is needed if your ad requires text. It's the body text that's displayed with the "Button 1 and Text - 120px by 90px" ad.

**AdvertiserId** - integer - The advertiser id. You can obtain this using the [[Advertiser endpoints]].

**IsActive** - boolean - True or false value that should indicate whether the Creative should be shown.

**AdTypeId** - integer - The price at which the Creative was purchased.

**SiteId** - integer - The site id that can be obtained when using the [[Site Endpoints]].

**Alt** - string - The text that's displayed when you hover over an ad.

**IsDeleted** - boolean - True or false value that should indicate whether the Creative should be deleted.

**IsSync** - boolean - True or false value that should indicate whether the ad is served synchronously. Default is false.

The result will include the unique creative ID that can be used to update or remove the creative in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test creative",
      "ImageName":"somelongstring.jpg",
      "Url":"http://adzerk.com",
      "Body":"Test",
      "AdvertiserId":123,
      "IsActive":true,
      "AdTypeId":1,
      "SiteId":1234,
      "Alt":"test",
      "IsDeleted":false,
      "IsSync":false
    }

## Update Creative
***

**PUT http://api.adzerk.net/v1/creative/12345**

**Parameters**

You should submit the properties below wrapped in a 'creative' object. For example, the following could be used to update a creative:

    "creative":{
      "Id":123
      "AdvertiserId":123,
      "Body":"Test",
      "SiteId":1234,
      "Url":"http://adzerk.com",
      "Title":"Test creative",
      "IsSync":false,
      "IsDeleted":false,
      "AdTypeId":1,
      "Alt":"test",
      "IsActive":true,
      "ImageName":"longstring.jpg"
    }
    
    
Properties:

See the properties in the Create section above.

The result will include the unique creative ID that can be used to update or remove the creative in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test creative",
      "ImageName":"somelongstring.jpg",
      "Url":"http://adzerk.com",
      "Body":"Test",
      "AdvertiserId":123,
      "IsActive":true,
      "AdTypeId":1,
      "SiteId":1234,
      "Alt":"test",
      "IsDeleted":false,
      "IsSync":false
    }

## Get Creative
***

**GET http://api.adzerk.net/v1/creative/12345**

**Parameters**

No parameters are needed. As long as the URL has the creative Id and it belongs to your network, you'll receive the creative object you requested.

The result will include the unique creative ID that can be used to update or remove the site in the future. Here is a sample result:

    {
      "Id":1234,
      "Title":"Test creative",
      "ImageName":"somelongstring.jpg",
      "Url":"http://adzerk.com",
      "Body":"Test",
      "AdvertiserId":123,
      "IsActive":true,
      "AdTypeId":1,
      "SiteId":1234,
      "Alt":"test",
      "IsDeleted":false,
      "IsSync":false
    }
