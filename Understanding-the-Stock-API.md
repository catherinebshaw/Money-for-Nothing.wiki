## Getting Started

The first step with APIs is figuring out which one you need.

For this project, we decided that we would use the [TIME_SERIES_DAILY API](https://www.alphavantage.co/documentation/#daily).
We chose this API over the intraday one because there was less data to deal with, making it easier to use.


## How to use the API

The [documentation and examples for the API](https://www.alphavantage.co/documentation/#daily) help understand how to use it.

The basic query is: https://www.alphavantage.co/query?

In addition, there are 3 requirements we must state: A "function", a "symbol", and an "api key". The requirements are added to the basic query, and each requirement is separated by a "&".

1. Our function for the daily API is "function=TIME_SERIES_DAILY"
- E.g. https://www.alphavantage.co/query?function=TIME_SERIES_DAILY

2. The Symbol is the group of letters used to identify a companies stock. The symbol for Apple Inc is symbol=AAPL.
- E.g. https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=AAPL

3. The final piece is API key. This normally can be attained by registering with the website. My apikey=RTGQ9JMEEPU9J881.
- E.g. https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=AAPL&apikey=RTGQ9JMEEPU9J881

Searching this query in the browser returns to us data in the form of JSON, which we can use to populate different fields on our page. However, using this query in javascript is a little more tricky. I'll explain after a quick message from our sponsors.