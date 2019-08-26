# server.js File
    'use strict'
    const express = require('express');
    const superagent = require('superagent');
    const app = express();
    app. set ('view engine', 'ejs');
    app.use(express.urlencoded({extended: true}));
    const PORT = process.env.PORT || 3000;
    app.get('/, newSearch);
    app.post('/book-search', searchForBook) // want to take form submission, and make a google request to Google books. 

    // Route Handlers

    function newSearch() (request, response) {
      response.render('pages/index');
    }

    function searchForBook(request, response){
      response.render('request.body');

    app.listen(PORT, () => console.log(`up on PORT ${PORT}`));

# Index.EJS File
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

# Files that exist in this sample project:
* server.js
* index.ejs
