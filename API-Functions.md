# General
* all Read functions are executed with HTTP GET requests
* all Create functions are executed with HTTP POST requests
* all Update functions are executed with HTTP PUT requests
* all Delete functions are executed as HTTP DELETE requests
* Search functions are executed as a GET request with URL parameters.
* API functions that return data do so via json objects.
* API fucntions that accept data do so via json objects in the request body.
* API functions do not return a Success or error state, this information is passed by the HTTP Status Code.

# API Functions

* [[Sessions | API Sessions]]
* [[Domains | API Domains]]