#We have updated our documentation! Check [here](http://dev.adzerk.com/reference#targeting-optimization-api) for the new page.     

##Deprecated instructions

Targeting optimization is a method of adjusting how eligible an ad is to serve in order to meet a performance goal, similar to eCPM Optimization. Unlike eCPM Optimization, targeting optimization enables you to set the desired goal outcome. 

Refer to [our knowledge base](http://help.adzerk.com/hc/en-us/articles/206304983-Targeting-Optimization) for more info. 

*_Note:_* _This feature is in Beta. Contact your account manager to get started._

## Modifying Targeting Optimization Weight

To view or reset the weights (eligibility percentage) of a targeting optimized flight, make an API request to the following endpoints.


### View targeting optimization weight

***

**GET https://api.adzerk.net/v1/flight/{id}/targetingoptimization/weights**

This will return the eligibility percentage of ads in the flight. If no percentage has been set, it will return as null.

#### Response

Here is the result of that call in JSON:

```
  {  
      "ads":{  
          "123456":null
      }
  }
```
 
#### curl

`curl -X GET -H "X-Adzerk-ApiKey:<APIKEY>" -H "Content-Type=application/x-www-form-urlencoded" http://api.adzerk.net/v1/flight/12345/targetingoptimization/weights`


## Reset targeting optimization weight
***

**POST https://api.adzerk.net/v1/flight/{id}/targetingoptimization/reset**

This resets the eligibility percentage to the default value, which is null. If the percentage is already null, the POST will not return a response.

### Parameters

None.

### Properties:

None.

### Response

```
  {  
      "ads":{  
          "123456":null
      }
  }
```

### curl

`curl -X POST -H 'X-Adzerk-ApiKey:<APIKEY>' http://api.adzerk.net/v1/flight/12345/targetingoptimization/reset`


## Modifying targeting optimization settings
***

Modifying the targeting optimization settings will modify the algorithm used to set the targeting optimization weights. _These settings apply to your entire network._

### Set Targeting Optimization Settings

**PUT https://api.adzerk.net/v1/targetingoptimization/settings**

This updates the targeting optimization settings for your network.

#### Parameters

You should submit the properties below wrapped in a 'settings' object. For example, the following could be used to update your network's settings:

```
{
  "RangeMin": 3,
  "RangeMax": 35,
  "PercentToAdjust": 50
}
```

#### Properties

**RangeMin** - integer - The lower limit (as a percentage) for how much targeting optimization should heat up or cool down when adjusting weights. Must be between 1 and 50. **Required**

**RangeMax** - integer - The upper limit (as a percentage) for how much targeting optimization should heat up or cool down when adjusting weights. Must be between 1 and 50. **Required**

**PercentToAdjust** - integer - The percentage of objects (such as sites) that will be adjusted when heating up/cooling down. Must be between 1 and 50. **Required**

#### Response

The result will return the settings you entered as a JSON object:

```
{  
    "PercentToAdjust":50,
    "RangeMax":35,
    "RangeMin":3
}
```


#### curl

`curl -X PUT -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/targetingoptimization/settings -d 'settings={"PercentToAdjust": 50, "RangeMax": 35, "RangeMin": 3}'`


### View targeting optimization settings
***

**GET https://api.adzerk.net/v1/targetingoptimization/settings**

This returns the targeting optimization settings for your network.

#### Parameters

None.

#### Response

Here is a sample result:

```
{  
    "PercentToAdjust":50,
    "RangeMax":35,
    "RangeMin":3
}
```

#### curl

`curl -X GET -H 'X-Adzerk-ApiKey:<APIKEY>' https://api.adzerk.net/v1/targetingoptimization/settings`