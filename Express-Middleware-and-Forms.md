'use strict';

const express = require('express');

const app = express();

// Middleware

// app.use tells express to use the function passed in the middle of routes

**app.use(express.static('./public'));** <---------- allows us to navigate to this folder. Is there a homeroute, we ask? nope. Is there any middleware? Yes! There is an index.html waiting for you, it says. Express.static therefore directs you to the public folder; if there is an index, it gives you the index. Additionally, it makes other files, like images, css, frontend javascript, etc, available. 

app.post('/contact', (req, res) => {

console.log('it worked');

// as long as the file is in the public folder, specified in express.static, I can send the file

res.sendFile('./thanks.html', {root: './public'});

});

const PORT = process.env.PORT;

app.listen(PORT, () => console.log(`app is up on PORT number %{PORT}`));

# Forms
* Forms are meant to talk to the server. 
* There are 5 types of routes that can hit the server
