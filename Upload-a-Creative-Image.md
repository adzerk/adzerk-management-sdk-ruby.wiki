#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#upload-creative-image) for the new page.     

##Deprecated instructions

POST https://api.adzerk.net/v1/creative/12345/upload

This endpoint attaches an image to a creative object.

In order to upload a creative image, you'll first need to create a creative either by itself using [[Creative Endpoints]] or part of a flight object using [[Creative Flight Map (Ad) Endpoints]]. 

Once you retrieve the ID of the new creative, create a new multi-part POST request using your API credentials and place the creativeId in the URL.

You will need to attach the image as a form submission to the form-field `image`. In curl, this is prefixed with an `@` sign, followed by the path to the file.

For example, this uploads the image `helloworld.gif` from the current directory:

```curl -X POST -H "X-Adzerk-ApiKey: <APIKEY>" https://api.adzerk.net/v1/creative/12345/upload -F "image=@helloworld.gif"```

### Size Override

To upload an image that is a different dimension than the creative's `adTypeId`, add the query parameter `sizeOverride=true` to the request URL:

```curl -X POST -H "X-Adzerk-ApiKey: <APIKEY>" https://api.adzerk.net/v1/creative/12345/upload?sizeOverride=true -F "image=@helloworld.gif"```


### Response

As a response, we will return the JSON `creative` object, showing the path to the uploaded image in Adzerk's CDN as the `ImageLink`:

    {  
        "Id":123456,
        "Title":"My Awesome Creative",
        "ImageName":"99b3fbedd2e9491195c9d0e5dc4d5a2f.gif",
        "Url":"http://www.adzerk.com",
        "Body":"\"\"",
        "AdvertiserId":12345,
        "IsActive":true,
        "AdTypeId":5,
        "Alt":"My alt tag",
        "IsDeleted":null,
        "IsSync":null,
        "IsHTMLJS":false,
        "Metadata":null,
        "ImageLink":"https://static.adzerk.net/Advertisers/99b3fbedd2e9491195c9d0e5dc4d5a2f.gif"
    }

### curl

`curl -X POST -H "X-Adzerk-ApiKey: <APIKEY>" https://api.adzerk.net/v1/creative/12345/upload -F "image=@helloworld.gif"`