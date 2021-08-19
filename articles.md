### [POST] Create Article Category
* URL: admin/articles/category/create/
* Permission: IsAdminUser
* Body:
    - name: str
* Success status code: 201 CREATED
* Example: 
``` 
# Request 
curl --location --request POST 'http://localhost:8000/api/admin/articles/category/create/' \
--data-raw '{
    "name": "Fantasy"
}' 

# Response
{
    "id": 1,
    "name": "Fantasy"
}
```

### [PUT] Update Article Category
* URL: admin/articles/category/update/PK/
* Permission: IsAdminUser
* Body:
    - name: str
* Success status code: 200 OK
* Example: 
``` 
# Request 
curl --location --request PUT 'http://localhost:8000/api/admin/articles/category/update/1/' \
--data-raw '{
    "name": "HighFantasy"
}' 

# Response
{
    "id": 1,
    "name": "HighFantasy"
}
```

### [PATCH] Partial Author Update
* URL: admin/articles/category/update/PK/
* Permission: IsAdminUser
* Body:
    - name: str
* Success status code: 200 OK
* Example: 
``` 
# Request 
curl --location --request PATCH 'http://localhost:8000/api/admin/articles/category/update/1/' \
--data-raw '{
    "name": "High-Fantasy"
}' 

# Response
{
    "id": 1,
    "name": "High-Fantasy"
}
```

### [DELETE] Delete Author
* URL: admin/articles/category/PK/
* Permission: IsAdminUser
* Body: null
* Success status code: 204 No Content
* Example: 
``` 
# Request 
curl --location --request DELETE 'http://localhost:8000/api/admin/articles/category/update/2/' 

# Response
{}
```

### [GET] List Article Category
* URL: admin/articles/category/
* Permission: IsAdminUser
* Body: null
* Success status code: 200 OK
* Example: 
``` 
# Request 
curl --location --request GET 'http://localhost:8000/api/admin/articles/category/' 

# Response
{
    "links": {
        "next": null,
        "previous": null
    },
    "page": 1,
    "total_pages": 1,
    "itens_per_page": 10,
    "total_itens": 2,
    "data": [
        {
            "id": 1,
            "name": "High-Fantasy"
        },
        {
            "id": 3,
            "name": "science-fiction"
        }
    ]
}
```