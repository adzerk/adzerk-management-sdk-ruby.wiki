#Budget Capping (Beta)

Budget caps will stop an ad from serving once a budget is reached. For example, if a flight is priced at $1.00 CPM and the budget is $1000, the flight will stop serving when Adzerk records 1 million impressions.  

The budget can be set on advertiser, campaign, or flight objects.

We will respect the most restrictive budgets. For example, if the budget for an advertiser is $5000 but the budget for an flight is only $1000, we will stop serving the flight when it reaches its budget. Conversely, if the advertiser budget was updated to $500, we will stop serving the $1000 flight as soon as the advertiser budget is exhausted.

Note that budget caps do not work with flat-rate flights.

## Getting Started With Budget Caps

First, the budget caps feature must be enabled for your account. Contact your account manager if you are not already enabled.

### Setting Up an Advertiser Budget

* Create or update an advertiser object. In the JSON payload, set the `CapType` to `4` to represent Budget Caps.
* Set an integer for either a `DailyCapAmount` or a `LifetimeCapAmount` or both. The value is US Dollars in cents. For example:

`"DailyCapAmount":200`

Sets a daily cap of $2.00.
* Note that if you set a `CapType` to any value other than `4` for an advertiser, we will return a 400 error.

curl:


### Setting Up a Campaign Budget

* Create or update an campaign object. In the JSON payload, set the `CapType` to `4` to represent Budget Caps.
* Set an integer for either a `DailyCapAmount` or a `LifetimeCapAmount` or both. The value is US Dollars in cents. For example:

`"DailyCapAmount":200`

Sets a daily cap of $2.00.
* Note that if you set a `CapType` to any value other than `4` for an advertiser, we will return a 400 error.

curl:


### Setting Up a Flight Budget

* Create or update a flight object. In the JSON payload, set the `CapType` to `4` to represent Budget Caps.
* Set an integer for either a `DailyCapAmount` or a `LifetimeCapAmount` or both. The value is US Dollars in cents. For example:

`"DailyCapAmount":200`

Sets a daily cap of $2.00.
    
curl:



