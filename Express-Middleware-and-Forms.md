'use strict';

const express = require('express');

const app = express();

// Middleware

// app.use tells express to use the function passed in the middle of routes

**app.use(express.static('./public'));** <---------- allows us to navigate to this folder. Is there a homeroute, we ask? nope. Is there any middleware? Yes! There is an index.html waiting for you, it says. Express.static therefore directs you to the public folder; if there is an index, it gives you the index. Additionally, it makes other files, like images, css, frontend javascript, etc, available. 

app.use(express.urlencoded({extended true})); // puts form data and stores it in the request body

app.post('/contact', (req, res) => { // only way to get through this is to go through a POST.

console.log('it worked');

// as long as the file is in the public folder, specified in express.static, I can send the file

res.sendFile('./thanks.html', {root: './public'}); 

});

const PORT = process.env.PORT;

app.listen(PORT, () => console.log(`app is up on PORT number %{PORT}`));

# Forms
* Forms are meant to talk to the server. 
* There are 5 types of routes that can hit the server
* To read data from a form, we need another bit of middleware. app.use tells it to use middleware, and we're going to use express.urlencoded.

# GET
* A URL request
* Asks the internet to get me GOOGLE.com

# POST 
* A URL request that comes with packets of information that are encrypted. 
* A method for traversing the internet that allows you to store information inside that is secure. 

