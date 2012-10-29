# Network Financials Endpoints

## Retrieve Payments Report
***

**POST http://api.adzerk.net/v1/payments**

**Parameters**

You can specify the criteria for the report using an object titled "payments".

Properties:

**StartDate** - Date (optional)- The start date for the report. By default, the start date is the first date of the current month.

**EndDate** - Date (optional)- The end date for the report. By default, the end date is the current date.

**SiteId** - Integer (optional) - If you want to target by site id, provide it using this parameter.

**PublisherAccountId** - Integer (optional) - If you want to target by publisher account id, provide it using this parameter.

----
Important note: If you want to retrieve all the payments for your network, you don't need to provide any parameters. Also, there's no need to target both SiteId *and* PublisherAccountId since there is only one PublisherAccount tied to every site.

----

Here is a sample payments object that will generate a  report for the Site with an id of 12:

    'payments': {
      'StartDate': '1/1/2011', 
      'EndDate': '5/16/2011', 
      'SiteId': 12
     }

Here is the result of that report in JSON:

    {
      "Name": "John Doe", 
      "CompanyName": "Adzerk", 
      "Impressions": "100000", 
      "CTR": "1.00%", 
      "Amount": "$1000.00"
    }