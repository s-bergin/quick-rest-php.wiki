# Request

## Supported HTTP methods
Quick REST PHP supports the following HTTP methods: 
- GET
- POST
- PUT
- DELETE

## Request Object Functionality
### param
'param' is an array of key=>value pairs. You can access the requested route's parameter values with:

```php
$app->get("/home/{ID}", function($request, $response){
    $accessedParam = $request->param->ID;
});
```

### query 
'query' allows the user to access query values passed in the url of the requested route. 

**e.g.**: the client requests a url
```php
http://127.0.0.1/quick-rest-php/index.php/home/4?Music=1
```

you can now access the 'Music' query parameter with: 
```php
$app->get("/home/{ID}", function($request, $response){
    $accessedQuery = $request->query->Music;
});
```
### body
'body' allows the user to access data in the body of a POST, PUT or DELETE request.__

The client sends the following payload:
```json
{
    "address" : "My address line ..."
}
```

You can now access the "address" property with: 

```php
$app->post("/home", function($request, $response){
    $accessedValue = $request->body["address"];
});
```

# Response

## Request Object Functionality
### statusCode()
Allows the user to set the HTTP response status code:

```php
$app->get("/home/{ID}", function($request, $response){
    $response->statusCode(201);
});
```

statusCode() will return an instance of the $response object, which allows for fluent interface. 

### json()
Allows the user to send a json to the client:

```php
$app->get("/home/{ID}", function($request, $response){
    $response->json("Hello, world!");
});
```

**json() will automatically respond with the appropriate status code of the HTTP request method.** 
However if you wish to respond with a custom status code you can use the following fluent interface:  

```php
$app->get("/home/{ID}", function($request, $response){
    $response->statusCode(200)->json("Hello, world!");
});
```
# Routing 
## Declaring a route
Routes should be a string which have the following pattern:
```php
'/base-url'
```

## Adding route parameters
Parameters are added to routes through the delimiters '{}':
```php
'/base-url/{ID}'
```
Where 'ID' becomes the parameter key. 

# App
## Request Object Functionality
### run()

Handle the HTTP request.

-returns a 404 if the requested route is not found. 

### get()
Allows the user to initialize a 'GET' route. 

get() takes the following parameters:
```php
get(String $uri, Function $callback)
```
### post()
Allows the user to initialize a 'POST' route. 

post() takes the following parameters:
```php
post(String $uri, Function $callback)
```

### put()
Allows the user to initialize a 'PUT' route. 

put() takes the following parameters:
```php
put(String $uri, Function $callback)
```
### delete()
Allows the user to initialize a 'DELETE' route. 

delete() takes the following parameters:
```php
delete(String $uri, Function $callback)
```
 
