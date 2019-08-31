## Resources
* ejs.co

## Overview
    'use strict'
    const express = require('express');
    const app = express();
    app.set('view engine', 'ejs) // Sets the default view engine (used to render html) to be ejs. Dynamic viewing of files occurs with the view engine. 
    
    // when using ejs, all files need to live in a "views" folder

    app.get('/', (request, response) => { 
      response.render('') // this is like the old way of writing 'response.sendFile
    });

    // create a route for the list file
    app.get('/list', (request, response) => {
      let list = ['apples', oranges', 'pears']
      response.render('list', {myList, list}); 
    });

    app.get('*', (request, response) => response.status(404.send('This route does not exist')); // this is a catch-all route. If we don't have a route listed somewhere above, it will catch it and send a 404.

    app.listen(PORT, () => console.log(`listening on ${PORT}`));

# EJS files
* A server-side templating library. We've used handlebars and jquery on the frontend. This is for the backend. Instead of having a static index.html, we would dynamically build the HTML anytime someone needs it. 
* We set a default rendering library for everything in Express that needs to render data. We use the command app.set. 
* We can pass objects into the ejs file. 
* When we just want the line to run but not to print as text, I leave off the equal "=" within the <% %>. 
* When we want the line to print as text:  <%= %>
* Isolate the first portion of an object that exists in a js file within an ejs file: <li> <%= myQuantities[0].name %> please buy <%= myQuantities[0].quantitiy %> of them <li>
* When working with a for loop: <% for(let i =0; i < myQuantities.length; i++}{ %>   <----- each line needs to be wrapped in %'s unless it's HTML. Remember to do a <% } %> at the end of the for loop. 

# Install: 
* npm install ejs

# Other folders besides server.js
* There's an index.ejs file, that has a <a href='/list"> and other HTML code.  It's pure html! You can use html for all files that have to be sent to the frontend. Makes it consistent. 
* There's a list.ejs file and a quantities.ejs file. 
