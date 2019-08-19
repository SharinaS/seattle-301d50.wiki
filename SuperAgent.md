An ajax API

# Characteristics
* light-weight
* flexible
* readable
* easy to learn (or so they say)
* works with Node.js

# Resources for SuperAgent
* Documentation for SuperAgent: https://visionmedia.github.io/superagent/

# Basics
* Make a request by invoking a method on the `request` object, 
* Send the request with `.then()`, `.end()` or `await()`
* You can pass an HTTP method with a string: `request('GET', '/search').then(success, failure);`
* You can use absolute URLs (absolute URLs in web browsers only work if the server implements CORS... but I'm not sure what this means yet)
* Can use DELETE, HEAD, PATCH, POST, and PUT requests

## Set Header Fields
* Invoke .set() with a field name and a value
`request`

   `.get('/search')`

   `.set('API-Key', 'foobar')`

   `.set('Accept', 'application/json')`

   `.then(callback);`

## .query() method
* .query() method accepts objects
* When used with GET, it forms a query-string
* Can use for HEAD requests

## .set() method
* Useful for setting the content type

## retry() method
* For retrying methods... this can be done automatically
* Be careful with this - you don't want multiple requests causing issues, like duplicate purchases
