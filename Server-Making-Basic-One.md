// linter and such files
// npm init -y
// npm install -S express dotenv
// touch .env 
// start coding by typing in nodemon to terminal
// [nodemon] to restart at any time, enter `rs`

// THE BUILD OF THE WORKING SERVER:
'use strict';

const express = require('express');
require('dotenv').config()

const app = express();

const PORT = process.env.PORT;

app.listen(PORT, () => {console.log(`app is up on PORT ${PORT}`)}); // note that it works without the arrow function, but it's not appropriate, nor will it work everywhere. 