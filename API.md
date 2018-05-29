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

