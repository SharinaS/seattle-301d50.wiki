Handlebars is not HTML, though it looks like HTML! 

## Resources:
### Learn Handlebars in 10 Minutes
* https://tutorialzine.com/2015/01/learn-handlebars-in-10-minutes
### Official Documentation
* http://handlebarsjs.com/

## Get the CDN:
Accessed from: https://cdnjs.com/libraries/handlebars.js/... use this min one: 
https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/4.1.2/handlebars.min.js

## In the HTML file:
(jquery script goes here)

`<script src= https://cdnjs.com/libraries/handlebars.js/></script>`

(other scripts go here)

## Deliver template to the browser by including it in a script tag:
Put the handlebar HTML code in the <head>. 

`<script id="entry-template" type="text/x-handlebars-template">`
  `<div class="entry">`

    `<h1>{{title}}</h1>  `

    `<div class="body">`

      `{{body}}`

    `</div>`

  `</div>`

`</script>`

(Even though it's in the HTML file, it's Javascript that lets us write html-like things.)

## In app.js file, put in two lines with var source and var template.
(get the HTML)

`var source   = document.getElementById("entry-template").innerHTML;`

(make a function to actually build copies)

`var template = Handlebars.compile(source); `

## Next, pass data into the template I built. The format should be one object.
// turn that data into html that matches our template.

`var context = {title: "My New Post", body: "This is my first post!"};`

`var html = template(context);`

## Can then use jQuery to append this into the DOM.
`$('main').append(html);`


# The Steps 
0. Build it out in the HTML to see what it will look like
1. Put in script tag in html, and replace string (value) that was hard copied with keys - match up key value pairs.
2. In JS file, use jQuery to get the html, ie, using forEach and .html()
3. Compile the html with Handlebars.compile
4. Append the compiled function so it shows up in the DOM

# Steps in JS file:
1. Get the html
2. Make a function to actually build copies
3. Get some data
4. turn that data into html that matches our template

