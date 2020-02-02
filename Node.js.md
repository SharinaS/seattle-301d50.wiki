Node is a framework that uses Google's V8 JavaScript engine and libuvu library. It:
* is event-based (so, everything that happens in Node is a reaction to an event)
* is single-threaded
* is non-blocking
* asynchronous
* compiles JS directly to native machine code for the computer to execute.
* comes with npm - a package manager
* provides tools to automate the process of developing a modern JS app.
* allows for running JS on the server.

## What It's Good For
* Apps that require real-time interaction
* Building APIs that handle lots of requests that are I/O driven
* Sites that have data streaming

## Node is Event-Based 
> ... when a new request comes in (one kind of event) the server will start processing it. If it then encounters a blocking I/O operation, instead of waiting for this to complete, it will register a callback before continuing to process the next event. When the I/O operation has finished (another kind of event), the server will execute the callback and continue working on the original request. 
- https://www.sitepoint.com/an-introduction-to-node-js/

## Compatibility Issues
* None to worry about

## Downsides
* Poorly handled errors can crash the entire process
* Has callback-based style of coding, which some folks dislike

## Upsides
* Speed
* Scalability
* Everything can be done in the same language
* Nodes "speaks" JSON
* It's easier to transition to Node Development than other server-side languages

## Installing a package locally to a project
* create a folder
* in terminal for that directly, type: `npm init -y` - this makes a package.json file in the same folder
* Install the lodash package, then save it as a project dependency (this allows developers to clone your project and use npm to install needed packages)
 
`npm install lodash --save`

* Create a js file, and add: 

`const _ = require('lodash');`

`const arr = [0, 1, false, 2, '', 3];`

`console.log(_.compact(arr));`

* run the script by typing into the terminal: `node file-name.js`


# Resources
* [Intro to Node.js](https://www.sitepoint.com/an-introduction-to-node-js/)
* [Node.js Tutorial from Tutorialspoint](https://www.tutorialspoint.com/nodejs/nodejs_introduction.htm)