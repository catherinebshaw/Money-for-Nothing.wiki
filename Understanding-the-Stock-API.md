## Getting Started

The first step with APIs is figuring out which one you need.

For this project, we decided that we would use the [TIME_SERIES_DAILY API](https://www.alphavantage.co/documentation/#daily).
We chose this API over the intraday one because there was less data to deal with, making it easier to use.


## How to use the API

The documentation and examples for the API help understand how to use it.

The basic query is: https://www.alphavantage.co/query?

In addition, there are 3 requirements we must state: A "function", a "symbol", and an "interval". The requirements are added to the basic query, and each requirement is separated by a "&".

1. Our function for the daily API is "function=TIME_SERIES_DAILY"
- E.g. https://www.alphavantage.co/query?**function=TIME_SERIES_DAILY**