### Structure
* _scraper_
  * _spiders_
    * _magento_spider.py_:  
This is spider for stacc magento website. Basically, you give the links of the certain product to get all needed information. In our case it is: name, timestamp, currency, price, shop_id and item_id. Picture url will be added in 3rd iteration. The solution should also be discussed with customer.
  * _items.py_:  
Class for defining object that we need to get from scraped website.
  * _maddlewares.py_:  
For now contains only self generated code.
  * _pipelines.py_:  
Class for eliminating duplicate entries.  
Class for saving scraped information to database. Will be implemented in 3rd iteration.
  * _settings.py_:  
Some basic scapy settings. Will also contain DB connection data in 3rd iteration.

### Using manual
* Install scrapy library
* In project root folder run `scrapy crawl magento`  
To save data to .csv file run `scrapy crawl magento -o items.csv -t csv`

### Installing MongoDB
* Get MongoDB database - https://www.mongodb.com/
* Create database and log directories
* Start your MongoDB database. To start MongoDB, invoke mongod.exe
* Connect to MongoDB. "C:\Program Files\MongoDB\Server\4.0\bin\mongo.exe"
	
### Major plans for next iteration
Scraped data saving to MongoDB
Documentation improvement

### Existing bugs that will be fixed in next iterations
* Some product prices are not parsed correctly, as some products (7 out of 106) don't have one fixed price on their page. For instance, [this product](http://178.62.113.8/home-decor/bed-bath/pillow-and-throw-set.html) has range of prices and [this product](http://178.62.113.8/accessories/jewelry/silver-desert-necklace.html) doesn't have price at all (it can be viewed after it has been added to cart).
* Currently there are not so many products in shop database, so if we take any particular category, all products from this category will be displayed on 1 page. Page limit is 36 items. So if there are 37+ products in one category, items on the next pages besides the first one will be ignored by scraper.
