In this article we are going to cover how to get started with the Adzerk API.

**The Adzerk API is currently in beta and could change at any time**

The first step to using the Adzerk API is to generate an API Key. Navigate to the Settings section of your Adzerk account and choose the API Keys tab. Click *Add a new API Key' and then copy the generated key to use in your code. 

To authenticate with the Adzerk API the API Key must be passed as a header with the name "X-Adzerk-ApiKey" on every request. Your API Key is the same as a username/password so be sure to treat it the same way.

You may also have to specify content-type header as "application/x-www-form-urlencoded" depending on what platform you're using.

**All of your API requests need to use SSL to protect your key**

The next step is to decide what action you want to perform - in this example let's get a report for the month of May.

First we need to craft the URL:

http://api.adzerk.net/v1/23/

All API requests should use the api.adzerk.net domain. (this can be CNAMEd if needed)

Next we have the version of the API (v1) and then the ID of your network. You can get this ID from the URL of the management application. 

Next we append the resource that we want to access to this URL:

http://api.adzerk.net/v1/23/report

Using this resource we can create a new report by using POST to send in a criteria object. *Currently the API only support JSON, but XML will soon be supported as well.*

The name of the object should be "critiera" and the following is the JSON format:

`{'StartDate': '5/1/2011', 'EndDate': '5/30/2011', 'GroupBy': ['day']}`

These are just some of the available settings for full details see the upcoming Reporting API documentation.

You can now execute the request and the results will be returned as a JSON object.

Here is a full example of using the API with RestSharp

    
    var client = new RestClient();
    client.BaseUrl = "http://api.adzerk.net/v1/23/";
    client.AddDefaultHeader("X-Adzerk-ApiKey", "0223F375AE09CA4E55A82FFA241A23282485");

    var request = new RestRequest();
    request.Method = Method.POST;
    request.Resource = "report";
    request.AddParameter("criteria", "{'StartDate': '1/1/2011', 'EndDate': '5/16/2011', 'GroupBy': ['day']}");
    RestResponse response = client.Execute(request);
    