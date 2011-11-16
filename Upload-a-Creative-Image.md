# Upload Creative Image
***

**POST http://api.adzerk.net/v1/creative/12345/upload**

In order to upload a creative image, you'll first need to create a creative either by itself using [[Creative Endpoints]] or linked to a flight using [[Creative Flight Map Endpoints]]. One you retrieve the Id of the new creative, simply create a new multi-part POST request using your API credentials and place the creative Id in the url. You'll want to make sure that you have the 'Content-type: application/json' header included as well.