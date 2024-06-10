# Building The Utility Matrix

session duration on a product page will be used as the implicit rating. If you have other metrics (e.g., frequency of pageviews), you can simply combine the metrics together using a weighted sum to compute a rating value.

Eventually we need our data to look like this:

![image](https://github.com/rogersi9/GA360Recommender/assets/87375351/7f06b9a7-b3e5-4621-9475-9df9827715d3)

**The action types:**
* Click through of product lists = 1,
* Product detail views = 2, 
* Add product(s) to cart = 3, 
* Remove product(s) from cart = 4, 
* Check out = 5, 
* Completed purchase = 6, 
* Refund of purchase = 7, 
* Checkout options = 8, 
* Unknown = 0.

**Rating system:**
* completed purchase is a 5 star.
* Checkout is a 4.5 star.
* add product to cart 4.
* product detail views [2, 4] based on duration vs average.
* Click through of product lists [0, 2] based on duration vs average.


### In the prototype phase we subsample large data; so taking Max 10,000 data points should be enough
### Query to get all necessary fields:

SELECT fullVisitorId, visitNumber, h.eCommerceAction.action_type, prod.productSKU, h.time, h.hitNumber

FROM bigquery-public-data.google_analytics_sample.ga_sessions_20170801, UNNEST(hits) as h, UNNEST(h.product) as prod

Where h.eCommerceAction.action_type != '0'

order by fullVisitorId asc, visitNumber asc, h.time asc

LIMIT 10000

***
1. Should I remove the visit number after the calculations and then sum the time spent on a certain product?
2. should we normalize? 280 --> 200 260-->200



