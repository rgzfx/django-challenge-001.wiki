### [POST] Create Author
* URL: admin/authors/create/
* Permission: IsAdminUser
* Body:
    - name: str
    - picture: str (url)
* Success status code: 201 CREATED
* Example: 
``` 
# Request 
curl --location --request POST 'http://localhost:8000/api/admin/authors/create/' \
--data-raw '{
    "name": "J. R. R. Tolkien",
    "picture": "https://en.wikipedia.org/wiki/J._R._R._Tolkien#/media/File:J._R._R._Tolkien,_1940s.jpg"
}' 

# Response
{
    "id": 1,
    "name": "J. R. R. Tolkien",
    "picture": "https://en.wikipedia.org/wiki/J._R._R._Tolkien#/media/File:J._R._R._Tolkien,_1940s.jpg"
}
```

### [PUT] Update Author
* URL: admin/authors/update/PK/
* Permission: IsAdminUser
* Body:
    - name: str
    - picture: str (url)
* Success status code: 200 OK
* Example: 
``` 
# Request 
curl --location --request PUT 'http://localhost:8000/api/admin/authors/update/1/' \
--data-raw '{
    "name": "John R. R. Tolkien",
    "picture": "https://en.wikipedia.org/wiki/J._R._R._Tolkien#/media/File:J._R._R._Tolkien,_1940s.jpg"
}' 

# Response
{
    "id": 1,
    "name": "John R. R. Tolkien",
    "picture": "https://en.wikipedia.org/wiki/J._R._R._Tolkien#/media/File:J._R._R._Tolkien,_1940s.jpg"
}
```

### [PATCH] Partial Author Update
* URL: admin/authors/update/PK/
* Permission: IsAdminUser
* Body:
    - name: str
    - picture: str (url)
* Success status code: 200 OK
* Example: 
``` 
# Request 
curl --location --request PATCH 'http://localhost:8000/api/admin/authors/update/1/' \
--data-raw '{
    "name": "John R. R. Tolkien"
}' 

# Response
{
    "id": 1,
    "name": "John Ronald Reuel Tolkien",
    "picture": "https://en.wikipedia.org/wiki/J._R._R._Tolkien#/media/File:J._R._R._Tolkien,_1940s.jpg"
}
```

### [DELETE] Delete Author
* URL: admin/authors/update/PK/
* Permission: IsAdminUser
* Body: null
* Success status code: 204 No Content
* Example: 
``` 
# Request 
curl --location --request DELETE 'http://localhost:8000/api/admin/authors/update/2/' 

# Response
{}
```

### [GET] List Authors
* URL: admin/authors/
* Permission: IsAdminUser
* Body: null
* Success status code: 200 OK
* Example: 
``` 
# Request 
curl --location --request GET 'http://localhost:8000/api/admin/authors/' 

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
            "name": "John Ronald Reuel Tolkien",
            "picture": "https://en.wikipedia.org/wiki/J._R._R._Tolkien#/media/File:J._R._R._Tolkien,_1940s.jpg"
        },
        {
            "id": 3,
            "name": "George Walton Lucas Jr",
            "picture": "https://en.wikipedia.org/wiki/George_Lucas#/media/File:George_Lucas_cropped_2009.jpg"
        }
    ]
}
```