# Publisher Endpoints

## List Publishers
***

**GET http://api.adzerk.net/v1/publisher**

Here is the result of that call in JSON:

    {
      "PageNumber":1,
      "PageSize":10,
      "TotalPages":1,
      "TotalItems":1,
      "Items:[{
        "Id":123,
        "FirstName":"John",
        "LastName":"Doe",
        "Address":{
          "Id":123,
          "Line1":"123 What St",
          "City":"Durham",
          "StateProvince":"NC",
          "PostalCode":"27701",
          "Country":"USA"
        },
        "PaypalEmail":"test@adzerk.com",
        "PaymentOption":"Paypal"
      }]
    }

## Create Publisher
***

**POST http://api.adzerk.net/v1/publisher**

**Parameters**

You should post the properties below wrapped in a 'publisher' object. For example, the following could be used to create a new publisher:

    "publisher":{  
      "FirstName":"John",  
      "LastName":"Doe",
      "CompanyName":"Test",
      "Address":{
        "Id":123,
        "Line1":"100 What St.",
        "Line2":"Apt. 123",
        "City":"Durham",
        "StateProvince":"NC",
        "PostalCode":"27701",   
        "Country":"USA"
       },
      "PaypalEmail":"test@adzerk.com",
      "PaymentOption":"1"
    }

Properties:

**FirstName** - string - The first name of the publisher.

**LastName** - string - The last name of the publisher.

**CompanyName** - string - (optional) - The name of the publisher's company.

**PaypalEmail** - string - The paypal email address that's used to pay the publisher.

**PaymentOption** - integer - The method that you want to use to pay your publishers. Should either be submitted as '1' for Paypal or '0' for check.

**Address** - address object - The address should be nested within the publisher object. Those fields are listed below:

**Line1** - string - The first address line.

**Line2** - string - The second address line.

**City** - string - The city for the publisher's address.

**StateProvince** - string - The state/province initial for the publisher's address.

**Country** - string - The country initial for the publisher's address.

**Postal Code** - string - The postal code for the publisher's address.

The result will include the unique publisher ID that can be used to update or remove the publisher in the future. Here is a sample result:

    {
      "Id":123,  
      "FirstName":"John",  
      "LastName":"Doe",
      "CompanyName":"Test",
      "Address":{
        "Id":123,
        "Line1":"100 What St.",
        "Line2":"Apt. 123",
        "City":"Durham",
        "StateProvince":"NC",
        "PostalCode":"27701",   
        "Country":"USA"
       },
      "PaypalEmail":"test@adzerk.com",
      "PaymentOption":"1"
    }

## Update Publisher
***

**PUT http://api.adzerk.net/v1/publisher/12345**

**Parameters**

You should submit the properties below wrapped in a 'publisher' object. For example, the following could be used to update a publisher:

    {
      "Id":123,  
      "FirstName":"John",  
      "LastName":"Doe",
      "CompanyName":"Test",
      "Address":{
        "Id":123,
        "Line1":"100 What St.",
        "Line2":"Apt. 123",
        "City":"Durham",
        "StateProvince":"NC",
        "PostalCode":"27701",   
        "Country":"USA"
       },
      "PaypalEmail":"test@adzerk.com",
      "PaymentOption":"1"
    }

Properties:

See the properties in the Create section above.

The result will include the unique publisher ID that can be used to update or remove the publisher in the future. Here is a sample result:

    {
      "Id":123,  
      "FirstName":"John",  
      "LastName":"Doe",
      "CompanyName":"Test",
      "Address":{
        "Id":123,
        "Line1":"100 What St.",
        "Line2":"Apt. 123",
        "City":"Durham",
        "StateProvince":"NC",
        "PostalCode":"27701",   
        "Country":"USA"
       },
      "PaypalEmail":"test@adzerk.com",
      "PaymentOption":"1"
    }

## Get Publisher
***

**GET http://api.adzerk.net/v1/publisher/12345**

**Parameters**

No parameters are needed. As long as the URL has the publisher Id and it belongs to your network, you'll receive the publisher object you requested.

The result will include the unique publisher ID that can be used to update or remove the publisher in the future. Here is a sample result:

    {
      "Id":123,  
      "FirstName":"John",  
      "LastName":"Doe",
      "CompanyName":"Test",
      "Address":{
        "Id":123,
        "Line1":"100 What St.",
        "Line2":"Apt. 123",
        "City":"Durham",
        "StateProvince":"NC",
        "PostalCode":"27701",   
        "Country":"USA"
       },
      "PaypalEmail":"test@adzerk.com",
      "PaymentOption":"1"
    }
