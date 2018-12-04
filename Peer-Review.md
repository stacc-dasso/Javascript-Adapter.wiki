## Project to review - [STACC's WooCommerce extension](https://github.com/stacc-dasso/woocommerce-extension)

## Code Review

Code is well structured. It is generally easy to understand, variables are named properly and not confusing. PHP code conventions are followed by developers. Comments are there as well, with proper description of `@params` and `@return` statements. There are no complaints about project structure too. Source code and tests are separated by different directories. It is good to see the use of Composer and Travis CI.

## Installation

Installation guide is very simple and understandable, difficult to make a mistake anywhere. Although it would be perfect to have some automation at this point. Maybe script for packing/unpacking necessary files directly into hosting machine file system?

## User Acceptance Testing

### Functional Requirements

### The extension shall show a message to the user upon successful installation.
![](https://github.com/stacc-dasso/Javascript-Adapter/wiki/img/1.png)  


Message is shown.  

### As a web store admin, I shall be able to establish a link to STACC’s recommender system from an admin panel by specifying an API key and shop ID.
![](https://github.com/stacc-dasso/Javascript-Adapter/wiki/img/2.png)  


Connection is established.  


Unfortunately rest of the functionality was not able to reproduce and test. Plugin itself was installed normally, it is displayed in the wordpress admin sidebar. But no activity was noticed. From the code it is seen that the logs are available on the `wp-content/debug.log` endpoint, but when proceeding to this link, the site returns a 404 error. The network tab in browser dev tools also does not show that any requests are sent or trying to be sent to an external address/resource. The instruction shows that everything should work, so we feel that the problem is somewhere in the plugin installation or identification. Perhaps it is worth adding more info to documentation.
