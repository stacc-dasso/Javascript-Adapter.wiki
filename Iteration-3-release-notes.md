### Improved functionality  
* Before, the view event was sent to API after clicking on an item. Now it is sent only when the product page is opened. This is better because before we had to read the product id from the url and some products did not have the id there. But almost all products have the id on their product page.  

### New functionality  
* Add to cart events are sent to API
* Checkout events are sent to API, but unfortunately it is not possible to get product id's from the checkout page. It has to be discussed with the customer how and where to get these. Right now hardcoded data is sent to API.  