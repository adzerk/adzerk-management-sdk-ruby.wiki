#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#budget-capping) for the new page.     

##Deprecated instructions

Budget Capping (Beta)

Budget caps will stop an ad from serving once a budget is reached. For example, if a flight is priced at $1.00 CPM and the budget is $1000, the flight will stop serving when Adzerk records 1 million impressions.  

The budget can be set on advertiser, campaign, or flight objects.

We will respect the most restrictive budgets. For example, if the budget for an advertiser is $5000 but the budget for an flight is only $1000, we will stop serving the flight when it reaches its budget. Conversely, if the advertiser budget was updated to $500, we will stop serving the $1000 flight as soon as the advertiser budget is exhausted.

Budget caps also work for second-price auctions and RTB flights where there isn't a steady stream of revenue per event.

Note that budget caps do not work with flat-rate flights. Also, flat-rate prices will be ignored in a campaign or advertiser's overall budget.

## Getting Started With Budget Caps

First, the budget caps feature must be enabled for your account. Contact your account manager if you are not already enabled.

### Setting Up an Advertiser Budget

* Create or update an advertiser object. In the JSON payload, set the `CapType` to `4` to represent Budget Caps.
* Set an integer for a `DailyCapAmount` or a `LifetimeCapAmount` or both. The value is in US Dollars. For example:

`"DailyCapAmount":200`

Sets a daily cap of $200.
* Note that if you set a `CapType` to any value other than `4` for an advertiser, we will return a 400 error.
* Any cap types you do not set will be returned in the response with a value of `null`. 


#### curl

 `curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/advertiser -d 'advertiser={"Title":"Budget cap","IsDeleted":false,"IsActive":true,"CapType":4, "DailyCapAmount":200}'`


### Setting Up a Campaign Budget

* Create or update an campaign object. In the JSON payload, set the `CapType` to `4` to represent Budget Caps.
* Set an integer for a `DailyCapAmount` or a `LifetimeCapAmount` or both. The value is in US Dollars. For example:

`"DailyCapAmount":200`

Sets a daily cap of $200.
* Note that if you set a `CapType` to any value other than `4` for an advertiser, we will return a 400 error.
* Any cap types you do not set will be returned in the response with a value of `null`. 


#### curl

` curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/campaign -d 'campaign={"Name":"Budget cap","StartDate":"1/1/2011","AdvertiserId":12345,"Price":0.1,"IsActive":true,"flights":[],"CapType":4,"DailyCapAmount":200}'`



### Setting Up a Flight Budget

* Create or update a flight object. In the JSON payload, set the `CapType` to `4` to represent Budget Caps.
* Set an integer for a `DailyCapAmount` or a `LifetimeCapAmount` or both. The value is in US Dollars. For example:

`"DailyCapAmount":200`

Sets a daily cap of $200.
* Any cap types you do not set will be returned in the response with a value of `null`. 

    
#### curl

` curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/flight -d 'flight={"Name":"Budget cap","StartDate":"1/1/2015","EndDate":"12/1/2015","CampaignId":12345,"PriorityId":12345,"GoalType":2,"IsActive":true,"Price":1,"Impressions":100,"Keywords":"doge,truck,wow","RateType":2,"NoEndDate":false,"IsUnlimited":false,"CapType":4,"DailyCapAmount":200}'`



