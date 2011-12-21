# Upload Creative Image
***

**POST http://api.adzerk.net/v1/creative/12345/upload**

In order to upload a creative image, you'll first need to create a creative either by itself using [[Creative Endpoints]] or linked to a flight using [[Creative Flight Map Endpoints]]. Once you retrieve the Id of the new creative, simply create a new multi-part POST request using your API credentials and place the creativeId in the url.

An example cURL request:

    curl -H "X-Adzerk-ApiKey: 1234SOMELONGGUID5678" http://api.adzerk.net/v1/creative/12345/upload -F "image=@250x250.gif"