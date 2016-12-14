# Flight Filtering Endpoints

## Filter flights in an account 

### Description

The endpoint returns a stream of line-delimited JSON where each line of output is a single JSON object representing one flight.

The flight object contains the properties of the flight as well as an array of the `AdIds` associated with that flight. Note that the endpoint does _not_ return ad objects. 

By default, the endpoint returns all flights saved in an account. To filter flights by:

- Start Date
- End Date
- active status
- archived status

use one or more query parameters described below in Arguments.

#### Filtering behavior



### Definition

GET http://URI

### Arguments

|Name|Data Type|Required|Description|Format|Default|
|---|---|---|---|---|---|
|`Start`|string|Y|First day to include in the report interval|String `"yyyy-MM-dd"` like  `"2015-12-02"`| |

### Requests

#### curl

`curl http://yomamma.com`

### Responses

|Name|Data Type|Description|
|---|---|---|
|`whoToGoFuck`|string|Isn't it obvious?|

#### curl

`{"whoToGoFuck":"yourself"}`

