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
* You can pass an HTTP method with a string: `request('GET', '/search').then(success, failure);`
* You can use absolute URLs (absolute URLs in web browsers only work if the server implements CORS... but I'm not sure what this means yet)
* Can use DELETE, HEAD, PATCH, POST, and PUT requests

# Methods to Consider
## .then(), .end() or await()
* Send the request 

## .set()
* Useful for setting the content type
* Set header fields
* Invoke .set() with a field name and a value

* .accept()
* Allows one to set the `Accept` header via a shorthand
* References `request.types` too, which works with extension suffix form (ie, 'json')

## .query() method
* .query() method accepts objects
* When used with GET, it forms a query-string
* Can use for HEAD requests

## .retry() method
* For retrying methods... this can be done automatically
* Be careful with this - you don't want multiple requests causing issues, like duplicate purchases
