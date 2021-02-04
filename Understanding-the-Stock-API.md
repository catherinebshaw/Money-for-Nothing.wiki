## Getting Started

The first step with APIs is figuring out which one you need.

For this project, we decided that we would use the [TIME_SERIES_DAILY API](https://www.alphavantage.co/documentation/#daily).
We chose this API over the intraday one because there was less data to deal with, making it easier to use.


## How to use the API

The [documentation and examples for the API](https://www.alphavantage.co/documentation/#daily) can help understand how to use it.

The basic query is: `https://www.alphavantage.co/query?`

**Additionally, there are 3 requirements** we must state: A "function", a "symbol", and an "API key". The requirements are added to the basic query, and each requirement is separated by a "&".

1. Our function for the daily API is `function=TIME_SERIES_DAILY`
- E.g. `https://www.alphavantage.co/query?function=TIME_SERIES_DAILY`

2. The Symbol is the group of letters used to identify a companies stock. The symbol for Apple Inc is `symbol=AAPL`.
- E.g. `https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=AAPL`

3. The final piece is the API key. This normally can be attained by registering with the website. My `apikey=RTGQ9JMEEPU9J881`.
- E.g. https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=AAPL&apikey=RTGQ9JMEEPU9J881

Searching this query in the browser returns to us data in the form of JSON, which we can use to populate different fields on our page. However, using this query in javascript is a little more tricky.

## Using the API Query in Javascript

To use the API in Javascript we need to use the `fetch()` function.
    
    fetch(https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=AAPL&apikey=RTGQ9JMEEPU9J881)

This function will run asynchronously, returning a pointer(promise) and running the remaining code while it loads the json data in the background (I think)

We can make the code will till the JSON data is loaded before proceeding with the rest of the code by using the `await` keyword.
    
    await fetch(https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=AAPL&apikey=RTGQ9JMEEPU9J881)

Using `await` makes it process synchronous (i think), and VS will ask us to prefix the encompassing function with `async`
    
    async function exampleFunction() {
        await fetch(https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=AAPL&apikey=RTGQ9JMEEPU9J881)
    }

We can take this a step further and equate the `await fetch()` statement to a variable for easy use in the future.
     
    async function exampleFunction() {
        var jsonObj = await fetch(https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=AAPL&apikey=RTGQ9JMEEPU9J881)
    }

Now by using the `jsonObj` variable we can delve into the object/array returned in the JSON data to pinpoint what we need.

## Using this in the project

Example taken from the project code

    // Uses the query to find the searched companies' information
    async function companySearch(query) {
      // API query is saved to a variable
      compInfo = await fetch(`https://www.alphavantage.co/query?function=OVERVIEW&symbol=${query}&outputsize=size&apikey=RTGQ9JMEEPU9J881`).then(r => 
      r.json())

      console.log(compInfo)
      // Saves needed information in their own variables
      sector = compInfo.Sector
      exchange = compInfo.Exchange
      qEarningsGrowthYOY = compInfo.QuarterlyEarningsGrowthYOY
      qRevenueGrowthYOY = compInfo.QuarterlyRevenueGrowthYOY
      compName = compInfo.Name
      yearHigh = parseFloat(compInfo["52WeekHigh"]).toFixed(2)
      yearLow = parseFloat(compInfo["52WeekLow"]).toFixed(2)

      // LOGS INFO TO THE CONSOLE
      console.log(`${query}'s info\nTheir sector is: [${sector}]\nTheir exchange is: [${exchange}]\nTheir Quarter Earnings is: 
      [${qEarningsGrowthYOY}]\nTheir Quarterly Revenue Growth is: [${qRevenueGrowthYOY}]`)
      console.log('query')

In the above example, we set the `await fetch()` function to equal `compInfo`, and then used `compInfo` to assign information from the object to their own variables.

    sector = compInfo.Sector

This sets whatever Sector is in the JSON data to the variable `sector`
