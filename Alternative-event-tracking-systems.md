We currently use GA. This works great -- we pay them money, they deliver a robust tracking and analytics experience. 

There are some limitations that are visible on the horizon: 
* Limits on the # of events we can track with our premium account
* Max 500 events tracked per session. Our most engaged users may hit this at some point, especially if we track a lot of metrics. 
* Some lack of flexibility in what we can track. We cannot easily track several metrics in one event and still get detailed data out (it gets averaged). 
* It's hard to add custom dimensions. There's also a limit on how many can be added.

One solution would be to run a self-hosted analytics pipeline. This is not recommended at this point (complexity, fragility, maintenance burden). There are at least two options:

- Short-term, per-project. If stats are need just for one project, spin up a small tracking service with a dedicated small postgres database to store event data. Once the article or interactive has lived out its lifecycle, spin down the database. This is recommended for specific stats collected over a defined time range. 

- Longer-term, flexible analytics system. One scalable method for managing this is as follows: 

1. Set up a tracking pixel on a CloudFront distribution. This provides fast, cheap global distribution at scale. 
2. Log all requests, especially including GET parameters to an S3 bucket using CloudFront's built-in logging tools. 
3. Ingest these logs using a service like [Logstash](https://www.elastic.co/products/logstash) into Elasticsearch, which can do both analysis and aggregation. Or, instead, use a small AWS Lambda function to parse the logs. 

[Pixel Ping](https://documentcloud.github.io/pixel-ping/) is a lightweight setup along similar lines.

[Snowplow Analytics](http://snowplowanalytics.com/) has a full suite of open-source tools that follow this model. Setting up all of them might be a good eventual goal. The full stack may be too heavyweight for the current NPR needs. 
