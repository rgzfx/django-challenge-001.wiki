## Login 

### [POST] Login
* URL: /login/
* Permission: AllowAny
* Body:
    - username: str (required)
    - password: str (required)
* Success status code: 200 OK
* Example: 
``` 
# Request 
curl --location --request POST 'http://localhost:8000/api/v1/token/' \
--data-raw '{"username": "jungledevs", "password": "123password"}'

# Response
{
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTYwMTY0OTE0OSwianRpIjoiYmZmNTBkNGE1MjgyNDJjY2E2OTM2MTJmNGY4Nzk3NjMiLCJ1c2VyX2lkIjoxOH0.DMF5wBQGZf-DFPQfyJ64QTNfdUyPWeKo3ENppark9Tw",
    "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjAwMzUzMTQ5LCJqdGkiOiIzZTc1ZjA5YjI2MzM0MWQ2OGIzNGNmZjhlNjkyNjBkYyIsInVzZXJfaWQiOjE4fQ.9OGNX9pL29gUtOK6nKc0_bAe6zWBpssvb2opOCzuk6A"
}
```

### [POST] Sign-up
* URL: /sign-up/
* Permission: AllowAny
* Body:
    - email: str
    - username: str
    - first_name: str
    - last_name: str
    - phone: str
    - password: str
    - birth_date: str 
* Success status code: 201 CREATED
* Example: 
``` 
# Request 
curl --location --request POST 'http://localhost:8000/api/sign-up/' \
--data-raw '{
    "email": "jungledevs@test.com",
    "username": "jungledevs",
    "first_name": "Jungle",
    "phone": "2025550194",
    "last_name": "Dev",
    "password": "123password"
    "birth_date": "2000-01-08" 
}' 

# Response
{
    "id": 2,
    "email": "jungledevs@test.com",
    "username": "jungledevs",
    "first_name": "Jungle",
    "phone": "2025550194",
    "last_name": "Dev",
    "password": "123password"
    "birth_date": "2000-01-08" 
}
```