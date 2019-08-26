## Resources
* https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Sending_and_retrieving_form_data

## Definitions
* Client - usually a web browser
* Server - usually a web server like express (the standard server framework for Node.js)
* HTML form - a simply configured HTTP request that sends data to a server, allowing the user to provide information that is then delivered in the HTTP request.
* When trying to reach a resource on the web, the following happens: The browser sends a REQUEST to a URL, which contains a header (containing global metadata about the browswer) + body (containing info for the server to process the REQUEST). 
* GET method - used by the browswer to ask the server to send back a specific resource. 

## The <form> Element
* It defines how the data will be sent.
* Two important attributes are action and method.
* When a user hits a submit button, the attributes configure the request.

### Action Attribute
* Defines where the data gets sent as a valid URL.
* If not included, the data is sent to the URL of the page containing the form: <form>
* Send to a relative or absolute URL: <form action="http://example.com">

### Method Attribute
* Defines how the data is sent. 
* Most common ways to transmit HTML form data are GET and POST methods.

### GET Method
* The method used to ask the server to send back a specific resource.
* <form action="http://example.com" method="get">
* An empty body is sent with the GET method so the form that is sent to the server appends data to the URL.
* Data is appended to the URL as a series of name/value pairs. Add a question mark + name/value pairs. Each name/value pair is separated by an &.
* Example HTTP request looks like this: (line 1) GET /?say=Hi&to=Mom HTTP/2.0 (line 2) Host: example.com
* Best only for small non-confidential data

### POST Method
* The method the browser uses to ask for a response from the server, given the data provided in the body of the HTTP request.
* When a form is sent using the POST method, the data is appended to the body of the HTTP request.
* <form action="http://example.com" method=post">
* Note that no data is appended to the URL, unlike the GET method. Data is included in the request body instead.
* Great for large amounts of data.

### Check to see what the HTTP request looks like:
* Inspect page
* Select "Network"
* Select "All"
* Select "page_name" in the "Name" tab
* Select Headers"

