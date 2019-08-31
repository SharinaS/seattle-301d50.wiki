```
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
```

# Files used to make the code worked above:
* server.js <------ where the meat and potato are (sample code above)
* thanks.html
* index.html <---- has a body, form. The form has labels, input types, more labels. Has the <form action="/contact" method="post">, which is how we visit the url. A form needs two things to talk to a server - action and method. Method is where you describe the HTTP method. Action tells you where to go. 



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

