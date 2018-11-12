### Improved functionality  
* Before, the view event was sent to API after clicking on an item. Now it is sent only when the product page is opened. This is better because before we had to read the product id from the url and some products did not have the id there. But almost all products have the id on their product page.  

### New functionality  
* Add to cart events are sent to API
* Checkout events are sent to API, but unfortunately it is not possible to get product id's from the checkout page. It has to be discussed with the customer how and where to get these. Right now hardcoded data is sent to API.  
* Hardcoded recommendations can be retrieved from the mockup API. The recommendations are hardcoded because we can't use STACC's real Recommender API. We only have to parse the response from the API, this is enough to show that it is working.
* JSON with recommendations from mockup API is parsed and the recommendations are shown on the main page and on every product's page. Recommender box has responsive design.
* Log file of test server is public on http://104.248.248.147/log.txt, the file does not refresh automatically when something new is logged, it has to be refreshed.
