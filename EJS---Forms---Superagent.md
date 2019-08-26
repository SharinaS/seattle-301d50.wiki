# server.js File
'use strict'

const express = require('express');

const superagent = require('superagent');

const app = express();

app. set ('view engine', 'ejs');

app.use(express.urlencoded({extended: true}));

const PORT = process.env.PORT || 3000;

app.get('/, newSearch);



**// Route Handlers**

    function newSearch() (request, response) {
      response.render('pages/index');
    }


app.listen(PORT, () => console.log(`up on PORT ${PORT}`));