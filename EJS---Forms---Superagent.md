# server.js File
    'use strict'
    const express = require('express');
    const superagent = require('superagent');
    const app = express();
    app.set ('view engine', 'ejs');
    app.use(express.static('./public'))  <---- css is static
    app.use(express.urlencoded({extended: true}));
    const PORT = process.env.PORT || 3000;
    app.get('/, newSearch);
    app.post('/book-search', searchForBook) // want to take form submission, and make a google request to Google books. 

    // Route Handlers

    function newSearch() (request, response) {
      response.render('pages/index');
    }

    function searchForBook(request, response){
      //request.body comes from the form from ejs
      // .search is the name of the input
      // [0] is the first thing which was the radio buttons 
      // console.log(request.body.search[0]

      response.render('request.body');  // query taken in from front end
      const url = `https://www.googleapis.com/books/v1/volumes?q=`
      if('title'){
        const query = `+intitle:${'dune'}`
        url = url + query;
    } else {
      const query = `+inauthor:${'frank herbert'}`
    }

    superagent.get(url).then(result => {
      console.log(result.body);
      response.send(result.body);
    });

    app.listen(PORT, () => console.log(`up on PORT ${PORT}`));

# Index.ejs File
    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset = "UTF=8">
      <meta name="viewport" ....
    ....
    <body>
    <form action="book-search" method = "POST>
      <fieldset>
        <legend> Search by Title or Author</legend>
        <label for="search"> // values get stored in an array because of linked 'search'
          <span>Title</span>
          <input type="radio" name="search" value="title">
        </label>

        <label for="search">
          <span>Author</span>
          <input type="radio" name="search" value="author">
        </label>

# style.css
    form {
      background: blue;
    }

# Files that exist in this sample project:
* server.js
* index.ejs
* style.css

# Public folder
* Everything else is secure and locked down behind firewalls (so you can't steal the server.js file, for example.
* It is not visible to the public as a folder, but the contents are exposed to the public
* If you have style.css outside of the public folder, your app won't be able to access it. As long as it's inside the public folder, it's accessible. 
