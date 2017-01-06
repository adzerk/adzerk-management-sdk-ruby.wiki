#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#rtb-endpoints) for the new page.     

##Deprecated instructions

Adzerk can integrate with real-time bidding providers to serve ads programmatically. Your account must be RTB enabled to use these features. If you aren't sure, check with your account manager.

For more information about Adzerk RTB in general, refer to our [knowledge base](http://help.adzerk.com/hc/en-us/articles/204838235-Getting-Started-With-RTB).

To create RTB advertisers and ads via the Management API, you must set additional properties on currently existing endpoints.

## Creating an RTB Advertiser

Use the endpoint **POST https://api.adzerk.net/v1/advertiser**. Include [all required properties](https://github.com/adzerk/adzerk-api/wiki/Advertiser-Endpoints/). 

### RTB Properties:

**PartnerId** - integer - The enum value of the RTB provider that will be delivering ads as the Adzerk advertiser. **Required.** Key:

    1 = Index Exchange
    2 = unassigned
    3 = Bidtellect
    4 = unassigned
    5 = Zemanta
    6 = Pubmatic (Native)

We will update this documentation with new values as we add new providers.

**RtbCustomFields** - string - JSON data provided by the RTB partner. If this is not sent by the provider, your account manager will supply you with the data for this property. **Required**.

### curl: 

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/advertiser -d 'advertiser={"Title":"Test advertiser","IsDeleted":false,"IsActive":true,"PartnerId":1,"RtbCustomFields:"{"something":true}"}'`

## Updating an RTB Advertiser

You can update properties of an RTB advertiser using the **PUT https://api.adzerk.net/v1/advertiser/{advertiserId}** endpoint. Refer to the [Advertiser Endpoints](https://github.com/adzerk/adzerk-api/wiki/Advertiser-Endpoints/) page.

## Creating RTB Flights and Campaigns

Use the endpoints **POST https://api.adzerk.net/v1/campaign** to create a new campaign and **POST https://api.adzerk.net/v1/flight** to create a new flight. Include all required properties.

The only requirement to enable these flights and campaigns for RTB is to use an `AdvertiserId` that has been set up with an RTB `PartnerId`.

*Note* that if you attempt to set a `RateType` in a flight other than 2 (CPM), we will override the `RateType` and set it as 2. This is the only option for RTB flights.

For more information, refer to the [Campaign Endpoints](https://github.com/adzerk/adzerk-api/wiki/Campaign-Endpoints/) and the [Flight Endpoints](https://github.com/adzerk/adzerk-api/wiki/Flight-Endpoints/).

## Creating RTB Creatives and Ads

Use the endpoint **POST https://api.adzerk.net/v1/flight/{flightId}/creative** to create a new RTB ad. You can create a new creative, or use a pre-existing creative. Include [all required properties](https://github.com/adzerk/adzerk-api/wiki/Creative-Flight-Map-%28Ad%29-Endpoints/).

### Creative RTB Properties:

**RtbCustomFields** - string - JSON data provided by the RTB partner. Note that this is different than the advertiser-level `RtbCustomFields`. This should also be provided by the RTB provider or your account manager.

#### rtbFormat

(Strong) Setting the `rtbFormat` in the `RtbCustomFields` string enables you to choose whether the RTB ad's source is an image or a custom native string that uses Adzerk macros to supply ad data. 

#### disableSubdomain

(Boolean) If true, any subdomains of the referrer URL will NOT be passed to the RTB provider on the request. Defaults to false.

##### String Values:

**"Image"** - Requests and responds with an image ad.

**"Custom Native Format (default)"** - Requests and responds with a native ad. 

Custom native ads should also include an `adTemplate` that uses macros to define the custom template. Refer to the Zemanta example in the curl example below:

```curl -X POST -H 'X-Adzerk-ApiKey:<API-KEY>' -H 'Content-Type: application/x-www-form-urlencoded'  -d 'creative={ "CampaignId":12345, "DistributionType":1, "IsActive":true, "FlightId":12345, "Creative":{"AdTypeId":5}, "RtbCustomFields":"{\"rtbFormat\":\"Custom Native Format (default)\",\"adTemplate\":\"URL: {{url}}\\nTITLE: {{title}}\\nIMAGE: {{externalUrl}}`\",\"auctionType\":\"Second Price (default)\",\"floorPrice\":\"0.01\",\"imageWidth\":\"300\",\"imageHeight\":\"250\",\"pubId\":\"12345\",\"pubName\":\"mazda\"}"}' http://api.adzerk.net/v1/flight/12345/creative```



### curl:

`curl 'X-Adzerk-ApiKey:<APIKEY>' -H 'Content-Type: application/x-www-form-urlencoded' 'https://api.adzerk.net/v1/flight/12345/creative' -X POST -d 'creative={ "CampaignId":123456, "DistributionType":1, "IsActive":true, "FlightId":12345, "Creative":{"AdTypeId":5}, "RtbCustomFields":"{"something":true}" }'`
