## Challenge001 Documentation

### Prod admin user to test:
```
username: rmd
password: 123

```

#### Base URL: 
http://localhost:8000/api/

#### Authentication: 
Thomas uses Bearer Token for its authentication. To use in request, it's necessary include the Authentication Token in the request header, as in example below. More information about how to generate, verify and refresh a token can be found in the [Login documentation](wiki/login).
```commandline
curl --location --request GET 'http://localhost:8000/api/articles/1/' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNTk2NjQ0MjExLCJqdGkiOiI4ZGEzMGVlYzI0OTM0YzkxYmNiZDBmYjQ3ZmI1MWM5OSIsInVzZXJfaWQiOjE4fQ.UGKrAXj4mjpVDYXPhW3vR7LFXiIpqjYvyYXKiEe19BI'
```

#### Expected errors
* 400 Bad Request

This error occurs when something in request is not as expected. When you view this error, check if any field in the body hasn't been declared or is invalid, also check if the user has full conditions to manipulate the object.

* 401 Unauthorized

This error occurs when you do not have valid authentication credentials to perform the request.


* 403 Forbidden

This error occurs when the user tries to request an endpoint when he is not allowed to do so. An example where this can happen is in accessing the user listing endpoint, which is only allowed for admins and not for ordinary users.

* 404 Not Found

This error occurs when trying to request an endpoint with a non-existent url or that has an object not found according to what was requested.

* 405 Method not allowed

This error occurs when the request method is different of the request allowed methods for the endpoint. An example is when you try access the create user url with DELETE method instead of POST.

* 500 Internal Server Error

This error occurs when the code contains errors or is broken. In this case, you need to communicate the error to developer team.

#### Index

* [Login API](wiki/login)
* [Authors API](wiki/authors)
* [Articles API](wiki/articles)