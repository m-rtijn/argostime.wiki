Crawlers are the small programs that gather the data you see on Argostimè. A great way to contribute is by adding a new crawlers (or updating the existing ones). In this guide we will discuss the process of creating a new crawler.

## Identify a good candidate shop
Before you can start adding a crawler, you should identify a good candidate shop. Look at the [open issues](https://github.com/m-rtijn/argostime/issues?q=is%3Aissue+is%3Aopen) if you need suggestions. A good candidate shop should have a dedicated page for each product from which we can at least extract:
- A unique URL
- A name of the product
- A unique product code and/or an EAN code
- A price tag

## Writing the crawler
You should place your crawler program in the `argostime/crawler/shop` directory. The filename should refer to the shop and be in lower case. Feel free to copy another crawler as a template. Don't forget to change the header with the name of the file, url of the shop and your own name in the copyright notice.

The file you just created should have a function `crawl_<shop name>(url: str) -> CrawlResult`. This function takes the URL of the page that should be crawled and outputs a `CrawlResult` object or raise an exception. Look at the `CrawlResult` class in `argostime/crawler/crawl_utils.py` to see which fields the object contains.

You must register your crawler function using the `@register_crawler(name: str, host: str, use_www: bool = True)` decorator. The `name` has to be the human readable name of the shop, for example `Albert Heijn` or `Simon Lévelt`. The `host` has to be set to the hostname the crawler is written for without the `www` subdomain, for example: `ah.nl` or `simonlevelt.nl`. If the shop does not support the `www` subdomain you must set `use_www` to `False` (by default this value is set to `True`).

The `CrawlResult` object that is returned should at least have the `url`, `product_name`, `product_code` fields filled out. If you set the `on_sale` field to `True`, `discount_price` must also be non-negative and non-zero. If you set the `on_sale` field to `False`, `normal_price` must be non-negative and non-zero.

### When to throw an exception
You should raise a `PageNotFoundException` when the page with the given URL could not be opened by the crawler. If the crawler cannot determine a required value in the page it should raise a `CrawlerException` instead. Please use the `logging.error()` method to log the issue before you raise an exception, this helps with debugging.

### How to extract values from the page
We use the [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/) package to crawl the HTML of the pages. However, if the shop provides a more machine readable format like an API, we prefer that over parsing HTML since it is more reliable!

### How to test your crawler
There is a script in the root directory called `check_url.py` which can be used to check the output of the crawler for a given url. For example, you could run: `./check_url.py https://www.ah.nl/producten/product/wi232374/kwekkeboom-oven-bitterballen`. Please, try out many different items with different kinds of discounts during testing before you submit a pull request.