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

### [PATCH] Partial Article Category Update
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

### [DELETE] Delete Article Category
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

### [POST] Create Article
* URL: admin/articles/create/
* Permission: IsAdminUser
* Body:
    - author: int-PK
    - category: int-PK
    - title: str 
    - firstParagraph: str
    - summary: str    
    - body: str
* Success status code: 201 CREATED
* Example: 
``` 
# Request 
curl --location --request POST 'http://localhost:8000/api/admin/articles/create/' \
--data-raw '{
    "author": 3,
    "category": 3,
    "title": "A New Hope: Star Wars: Episode IV",
    "firstParagraph": "<p>A death-white wasteland stretches from horizon to horizon. The tremendous heat of two huge twin suns settle on a lone figure, Luke Skywalker, a farm boy with heroic aspirations who looks much younger than his eighteen years.</p>",
    "summary": "<p>A long time ago, in a galaxy far, far away... A vast sea of stars serves as the backdrop for the main title. War drums echo through the heavens as a rollup slowly crawls into infinity. It is a period of civil war.</p>",
    "body": "<p>A light wind whips at him as he adjusts several valves on a large battered moisture vaporator which sticks out of the desert floor much like an oil pipe with valves. He is aided by a beatup tread-robot with six claw arms. The little robot appears to be barely functioning and moves with jerky motions. A bright sparkle in the morning sky catches Luke&apos;s eye and he instinctively grabs a pair of electrobinoculars from his utility belt.</p>"
}' 

# Response
{
    "id": 2,
    "author": 3,
    "category": 3,
    "title": "A New Hope: Star Wars: Episode IV",
    "summary": "<p>A long time ago, in a galaxy far, far away... A vast sea of stars serves as the backdrop for the main title. War drums echo through the heavens as a rollup slowly crawls into infinity. It is a period of civil war.</p>",
    "firstParagraph": "<p>A death-white wasteland stretches from horizon to horizon. The tremendous heat of two huge twin suns settle on a lone figure, Luke Skywalker, a farm boy with heroic aspirations who looks much younger than his eighteen years.</p>",
    "body": "<p>A light wind whips at him as he adjusts several valves on a large battered moisture vaporator which sticks out of the desert floor much like an oil pipe with valves. He is aided by a beatup tread-robot with six claw arms. The little robot appears to be barely functioning and moves with jerky motions. A bright sparkle in the morning sky catches Luke&apos;s eye and he instinctively grabs a pair of electrobinoculars from his utility belt.</p>"
}
```

### [PUT] Update Article Category
* URL: admin/articles/update/PK/
* Permission: IsAdminUser
* Body:
    - author: int-PK
    - category: int-PK
    - title: str 
    - firstParagraph: str
    - summary: str    
    - body: str
* Success status code: 200 OK
* Example: 
``` 
# Request 
curl --location --request PUT 'http://localhost:8000/api/admin/articles/update/2/' \
--data-raw '{
    "author": 3,
    "category": 3,
    "title": "Star Wars: Episode IV A New Hope",
    "firstParagraph": "<p>A death-white wasteland stretches from horizon to horizon. The tremendous heat of two huge twin suns settle on a lone figure, Luke Skywalker, a farm boy with heroic aspirations who looks much younger than his eighteen years.</p>",
    "summary": "<p>A long time ago, in a galaxy far, far away... A vast sea of stars serves as the backdrop for the main title. War drums echo through the heavens as a rollup slowly crawls into infinity. It is a period of civil war.</p>",
    "body": "<p>A light wind whips at him as he adjusts several valves on a large battered moisture vaporator which sticks out of the desert floor much like an oil pipe with valves. He is aided by a beatup tread-robot with six claw arms. The little robot appears to be barely functioning and moves with jerky motions. A bright sparkle in the morning sky catches Luke&apos;s eye and he instinctively grabs a pair of electrobinoculars from his utility belt.</p>"
}' 

# Response
{
    "id": 2,
    "author": 3,
    "category": 3,
    "title": "Star Wars: Episode IV A New Hope",
    "summary": "<p>A long time ago, in a galaxy far, far away... A vast sea of stars serves as the backdrop for the main title. War drums echo through the heavens as a rollup slowly crawls into infinity. It is a period of civil war.</p>",
    "firstParagraph": "<p>A death-white wasteland stretches from horizon to horizon. The tremendous heat of two huge twin suns settle on a lone figure, Luke Skywalker, a farm boy with heroic aspirations who looks much younger than his eighteen years.</p>",
    "body": "<p>A light wind whips at him as he adjusts several valves on a large battered moisture vaporator which sticks out of the desert floor much like an oil pipe with valves. He is aided by a beatup tread-robot with six claw arms. The little robot appears to be barely functioning and moves with jerky motions. A bright sparkle in the morning sky catches Luke&apos;s eye and he instinctively grabs a pair of electrobinoculars from his utility belt.</p>"
}
```

### [PATCH] Partial Article Update
* URL: admin/articles/update/PK/
* Permission: IsAdminUser
* Body:
    - author: int-PK
    - category: int-PK
    - title: str 
    - firstParagraph: str
    - summary: str    
    - body: str
* Success status code: 200 OK
* Example: 
``` 
# Request 
curl --location --request PATCH 'http://localhost:8000/api/admin/articles/update/2/' \
--data-raw '{
    "title": "Star Wars Episode IV: A New Hope"
}' 

# Response
{
    "id": 2,
    "author": 3,
    "category": 3,
    "title": "Star Wars Episode IV: A New Hope",
    "summary": "<p>A long time ago, in a galaxy far, far away... A vast sea of stars serves as the backdrop for the main title. War drums echo through the heavens as a rollup slowly crawls into infinity. It is a period of civil war.</p>",
    "firstParagraph": "<p>A death-white wasteland stretches from horizon to horizon. The tremendous heat of two huge twin suns settle on a lone figure, Luke Skywalker, a farm boy with heroic aspirations who looks much younger than his eighteen years.</p>",
    "body": "<p>A light wind whips at him as he adjusts several valves on a large battered moisture vaporator which sticks out of the desert floor much like an oil pipe with valves. He is aided by a beatup tread-robot with six claw arms. The little robot appears to be barely functioning and moves with jerky motions. A bright sparkle in the morning sky catches Luke&apos;s eye and he instinctively grabs a pair of electrobinoculars from his utility belt.</p>"
}
```

### [DELETE] Delete Article
* URL: admin/articles/update/PK/
* Permission: IsAdminUser
* Body: null
* Success status code: 204 No Content
* Example: 
``` 
# Request 
curl --location --request DELETE 'http://localhost:8000/api/admin/articles/update/3/' 

# Response
{}
```

### [GET] Admin List Article
* URL: admin/articles/
* Permission: IsAdminUser
* Body: null
* Success status code: 200 OK
* Example: 
``` 
# Request 
curl --location --request GET 'http://localhost:8000/api/admin/articles/' 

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
            "author": 1,
            "category": 1,
            "title": "The Lord of the Rings The Fellowship of the Ring",
            "summary": "<p>Three Rings for the Elven-kings under the sky, Seven for the Dwarf-lords in their halls of stone,Nine for Mortal Men doomed to die,One for the Dark Lord on his dark throneIn the Land of Mordor where the Shadows lie.</p>",
            "firstParagraph": "<p>When Mr. Bilbo Baggins of Bag End announced that he<br />would shortly be celebrating his eleventy-first birthday with<br />a party of special magnificence, there was much talk and<br />excitement in Hobbiton.</p>",
            "body": "<p>Bilbo was very rich and very peculiar, and had been the<br />wonder of the Shire for sixty years, ever since his remarkable<br />disappearance and unexpected return. The riches he had<br />brought back from his travels had now become a local legend,<br />and it was popularly believed, whatever the old folk might<br />say, that the Hill at Bag End was full of tunnels stuffed with<br />treasure.</p>"
        },
        {
            "id": 2,
            "author": 3,
            "category": 3,
            "title": "Star Wars Episode IV: A New Hope",
            "summary": "<p>A long time ago, in a galaxy far, far away... A vast sea of stars serves as the backdrop for the main title. War drums echo through the heavens as a rollup slowly crawls into infinity. It is a period of civil war.</p>",
            "firstParagraph": "<p>A death-white wasteland stretches from horizon to horizon. The tremendous heat of two huge twin suns settle on a lone figure, Luke Skywalker, a farm boy with heroic aspirations who looks much younger than his eighteen years.</p>",
            "body": "<p>A light wind whips at him as he adjusts several valves on a large battered moisture vaporator which sticks out of the desert floor much like an oil pipe with valves. He is aided by a beatup tread-robot with six claw arms. The little robot appears to be barely functioning and moves with jerky motions. A bright sparkle in the morning sky catches Luke&apos;s eye and he instinctively grabs a pair of electrobinoculars from his utility belt.</p>"
        }
    ]
}
```
### [GET] Search artichles by category
* URL: admin/articles/
* Permission: AllowAny
* Body: null
* Success status code: 200 OK
* Example: 
``` 
# Request 
curl --location --request GET 'http://localhost:8000/api/articles/?category=fantasy' 

# Response
{
    "links": {
        "next": null,
        "previous": null
    },
    "page": 1,
    "total_pages": 1,
    "itens_per_page": 10,
    "total_itens": 1,
    "data": [
        {
            "id": 1,
            "author": {
                "id": 1,
                "name": "John Ronald Reuel Tolkien",
                "picture": "https://en.wikipedia.org/wiki/J._R._R._Tolkien#/media/File:J._R._R._Tolkien,_1940s.jpg"
            },
            "category": "High-Fantasy",
            "title": "The Lord of the Rings The Fellowship of the Ring",
            "summary": "<p>Three Rings for the Elven-kings under the sky, Seven for the Dwarf-lords in their halls of stone,Nine for Mortal Men doomed to die,One for the Dark Lord on his dark throneIn the Land of Mordor where the Shadows lie.</p>"
        }
    ]
}
```

### [GET] Anonymous Article Detail
* URL: admin/articles/category/
* Permission: AllowAny
* Body: null
* Success status code: 200 OK
* Example: 
``` 
# Request 
curl --location --request GET 'http://localhost:8000/api/articles/?category=fantasy' 

# Response
{
    "id": 1,
    "author": {
        "id": 1,
        "name": "John Ronald Reuel Tolkien",
        "picture": "https://en.wikipedia.org/wiki/J._R._R._Tolkien#/media/File:J._R._R._Tolkien,_1940s.jpg"
    },
    "category": "High-Fantasy",
    "title": "The Lord of the Rings The Fellowship of the Ring",
    "summary": "<p>Three Rings for the Elven-kings under the sky, Seven for the Dwarf-lords in their halls of stone,Nine for Mortal Men doomed to die,One for the Dark Lord on his dark throneIn the Land of Mordor where the Shadows lie.</p>",
    "firstParagraph": "<p>When Mr. Bilbo Baggins of Bag End announced that he<br />would shortly be celebrating his eleventy-first birthday with<br />a party of special magnificence, there was much talk and<br />excitement in Hobbiton.</p>"
}
```

### [GET] Authenticated Article Detail
* URL: admin/articles/category/
* Permission: AllowAny
* Body: null
* Success status code: 200 OK
* Example: 
``` 
# Request 
curl --location --request GET 'http://localhost:8000/api/articles/?category=fantasy' 

# Response
{
    "id": 1,
    "author": {
        "id": 1,
        "name": "John Ronald Reuel Tolkien",
        "picture": "https://en.wikipedia.org/wiki/J._R._R._Tolkien#/media/File:J._R._R._Tolkien,_1940s.jpg"
    },
    "category": "High-Fantasy",
    "title": "The Lord of the Rings The Fellowship of the Ring",
    "summary": "<p>Three Rings for the Elven-kings under the sky, Seven for the Dwarf-lords in their halls of stone,Nine for Mortal Men doomed to die,One for the Dark Lord on his dark throneIn the Land of Mordor where the Shadows lie.</p>",
    "firstParagraph": "<p>When Mr. Bilbo Baggins of Bag End announced that he<br />would shortly be celebrating his eleventy-first birthday with<br />a party of special magnificence, there was much talk and<br />excitement in Hobbiton.</p>",
    "body": "<p>Bilbo was very rich and very peculiar, and had been the<br />wonder of the Shire for sixty years, ever since his remarkable<br />disappearance and unexpected return. The riches he had<br />brought back from his travels had now become a local legend,<br />and it was popularly believed, whatever the old folk might<br />say, that the Hill at Bag End was full of tunnels stuffed with<br />treasure.</p>"
}
```