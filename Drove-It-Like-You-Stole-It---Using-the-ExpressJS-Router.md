# What is ROUTER????

Router is like a mini express app. It provides routing APIs like .use, .get, .param, and route without all the bells and whistles of the full express app.

## Give Me DETAILS!

OK. 

* **express.Router()** calls an instance of the router and then routes can be applied to it after which it will tell the app to use those routes. Multiple express.Router()s can be created and applied to an app (ex. basic routes, authenticated routes, API routes, etc.)


* **router.use()** defines the middleware. The definition can be applied to all the requests that come into the app for a specific instance of Router.

# **!!!!!! ORDER IS IMPORTANT !!!!!!**

There is zero hoisting going on here. Everything, and I mean _everything_ will happen in the order it appears. So be sure to place middleware before the Route!

* **router.param()** is how to use route middleware to validate parameters. 

* **app.route()** is a shortcut to the Router and is useful for defining multiple requests on a route.

## Here is an example of ExpressJS Router in action: 

```// server.js

...

// we'll create our routes here

// get an instance of router
var router = express.Router();

...

// route middleware to validate :name
router.param('name', function(req, res, next, name) {
    // do validation on name here
    // blah blah validation
    // log something so we know its working
    console.log('doing name validations on ' + name);

    // once validation is done save the new item in the req
    req.name = name;
    // go to the next thing
    next(); 
});

// route with parameters (http://localhost:8080/hello/:name)
router.get('/hello/:name', function(req, res) {
    res.send('hello ' + req.name + '!');
});

// apply the routes to our application
app.use('/', router);

...
```