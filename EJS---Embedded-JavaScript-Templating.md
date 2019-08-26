# Resources:
* Simple tutorial and setup -- https://www.youtube.com/playlist?list=PL7sCSgsRZ-slYARh3YJIqPGZqtGVqZRGt
* Instructions and documentation -- https://scotch.io/tutorials/use-ejs-to-template-your-node-application
* Source code for EJS tutorial -- https://github.com/scotch-io/node-ejs
* Making Partials -- https://medium.com/@henslejoseph/ejs-partials-f6f102cb7433

# EJS Basics
## About EJS
Allows the programmer to include the parts of the site that repeat with EJS, and pass data to the views. It is for applications that need speedy templating. It integrates with Express. In otherwords, it allows the developer to build the HTML page with plain JavaScript. It compiles and renders quickly. 

## Setting up ejs
npm init -y
npm install --save express body-parser cors ejs

Within server.js, we create an instance of the server, exprss. We configure our express server to run everything through body parser and everything through cors. We set the views folder to handle all the views that we are creating. We create the view engine, which we set to ejs. We create a get route for the route directory, and we set up the app to listen on a particular port. 

## Inject value into EJS view and evaluate that value:
Within server.js, we create, within app.get('/'...), a variable. Then, we go into the ejs file and add these symbols to insert the variable: <%= variable_here %>. That equals sign means it is going to evaluate a variable. It's like handlebars. If we had an image tag, we'd do this: <img src ="<%= foo %>" alt="">. For an API call, and we want to delete something, write something like this: <a href="/<%= foo.id %>/destroy"></a>. Can pass arrays into the symbols too.

## Iterate over an array value: 
Within the server.js file, within the app.get code block, we write the array, in this case, called people. Within the ejs file, we write an unordered list, like this:
`<ul>`

  `<% for(var person of people) { %>`

  `<li><%= person.name %></li>`

  `<% } %>`

`</ul>`

## Use If/Else Statement
Referring to an array that is written in the server.js file called people, we can write an if/else statement in the index.ejs file. 

` <ul>`

  `<% for(var person of people) { %>`

    <% if(person.name === 'dave') { %>
    
    <li>This is definitely <%= person.name %>!!!</li>

    <% } else { %>

    <li>This is definitely not dave!!! This is <%= person.name</li>

    <% } %>

  `<% } %>`

 `</ul>`

# EJS Partials
## Why to Use Partials and What's Going On
Partials are used when you want to use the same HTML over and again in multiple views. A collection of code is defined in a file, and then used wherever you need it.
* Reusable text that stays static
* footers
* Nav bars

## The Overview of making partials
* Create a file for just the HTML for the specific portion of the page you wish to work on, such as the nav bar. 
* Do the same for any other section that can be repeated across the website, such as the footer
* The extension for these files will be .ejs. For example, navbar.ejs
* Now, that navbar.ejs partial is defined.
* Any partial is used in the home.ejs and post.ejs templates.

## The Syntax for making Partials
* Any JS or non-HTML syntax is included in templates surrounded by <% %> delimiters
* Wherever you want to add a partial, use <%- include(PARTIAL_FILE)%>
* Example: within views/home.ejs file, one can write the following wherever you want a navbar: `<%- include('partials/navbar') %>`
* Note the single dash after the percent sign. The above snippit says, go to the directory partials, and look for the navbar file. 
* Within the navbar file, with extension of .ejs, we can write HTML! 
* Now, that navbar.ejs file can be used over and over in various places. 


