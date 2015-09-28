# Creative Endpoints

## List Creatives
***

**GET http://api.adzerk.net/v1/advertiser/1234/creatives**

Here is the result of that call in JSON:

    {
      "TotalPages":1,
      "Items":[{
        "AdvertiserId":123,
        "Body":"Test",
        "Url":"http://test.com/",
        "Title":"Test",
        "IsSync":false,
        "Id":1234,
        "IsDeleted":false,
        "AdTypeId":2,
        "Alt":"Test",
        "IsActive":true,
        "ScriptBody":"<html></html>",
        "IsHTMLJS":true,
        "ImageName":"somelongstring.jpg",
        "ImageLink":"http://somecdn.com/somelongstring.jpg",
        "Metadata": JSON object as string
      }]
    }

## Create Creative
***

**POST http://api.adzerk.net/v1/creative**

**Parameters**

You should post the properties below wrapped in a 'creative' object. For example, the following could be used to create a new creative:

    creative={
      "AdvertiserId":123,
      "Body":"Test",
      "Url":"http://adzerk.com",
      "Title":"Test creative",
      "IsDeleted":false,
      "AdTypeId":1,
      "Alt":"test",
      "IsActive":true,
      "Metadata": JSON object as string,
      "ImageLink":"http://somecdn.com/somelongstring.jpg"
    }

Properties:

**Title** - string - A short description of the creative.

**ImageName** - string (optional) - The file name as it's stored in our database. It's not needed to create a creative, but it will be passed back to you in the result view. If you manually enter a string in, it will result in a null string.

**Url** - string (optional) - This field is the url that you want your ad to redirect to.

**Body** - string - This field is needed if your ad requires text. It's the body text that's displayed with the "Button 1 and Text - 120px by 90px" ad. In the UI, it's referenced as "Text".

**AdvertiserId** - integer - The advertiser id. You can obtain this using the [[Advertiser endpoints]].

**IsActive** - boolean - True or false value that should indicate whether the Creative should be shown.

**AdTypeId** - integer - Refers to the size of the creative. These id's are specified in [[Ad Types]]

**Alt** - string - The text that's displayed when you hover over an ad.

**IsDeleted** - boolean - True or false value that should indicate whether the Creative should be deleted.

**IsHTMLJS** - boolean (optional) - True or false value that should indicate whether or not you want to override the image with an HTML or Javascript ad. If this value is true, the ScriptBody field should have a value.

**ScriptBody** - string (optional) - If the IsHTMLJS field is provided and is true, then this field needs to be filled in with a HTML/Javascipt ad.

**Metadata** - JSON object - Add custom metadata to your creative. Note that this should be a JSON object as a string, for example:

```json
{
  ...
  "Metadata": "{ \"foo\":1234 }"
}
```

Urlencode the entire Metadata string to support URLs and characters that can break the JSON object.

**ImageLink** - string - The URL of an image hosted remotely. Use if you are serving an image file without uploading it to Adzerk's CDN or calling it in the `ScriptBody`. 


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
      "Alt":"test",
      "IsDeleted":false,
      "IsSync":false,
      "Metadata":JSON object as string,
      "ImageLink":"http://somecdn.com/somelongstring.jpg"
    }

## Update Creative
***

**PUT http://api.adzerk.net/v1/creative/12345**

**Parameters**

You should submit the properties below wrapped in a 'creative' object. For example, the following could be used to update a creative:

    creative={
      "Id":123
      "AdvertiserId":123,
      "Body":"Test",
      "Url":"http://adzerk.com",
      "Title":"Test creative",
      "IsDeleted":false,
      "AdTypeId":1,
      "Alt":"test",
      "IsActive":true,
      "Metadata":JSON object as string,
      "ImageLink":"http://somecdn.com/somelongstring.jpg"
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
      "Alt":"test",
      "IsDeleted":false,
      "IsSync":false,
      "Metadata":JSON object as string,
      "ImageLink":"http://somecdn.com/somelongstring.jpg"
    }

## Get Creative
***

**GET http://api.adzerk.net/v1/creative/12345**

**Parameters**

No parameters are needed. As long as the URL has the creative Id and it belongs to your network, you'll receive the creative object you requested.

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
      "Alt":"test",
      "IsDeleted":false,
      "IsSync":false,
      "Metadata":JSON object as string,
      "ImageLink":"http://somecdn.com/somelongstring.jpg"
    }
