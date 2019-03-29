# API Documentation

The API is built using the DjangoRestFramework using generic ViewSet. 

The `list()` method of the class is used to return a list of all objects, `retrieve()` for a single object specified by the id in the url, and `create()` for creating a new object. These methods are left as the default of the parent class unless otherwise specified. For more information see the [django-rest-framework documentation.](https://www.django-rest-framework.org/api-guide/viewsets/)

## PostViewSet
Base on `ReadOnlyModelViewset`

The view for endpoints `/posts`, `/posts/{post_id}`, `posts/{post_id}/comments`.

### posts/
|Method|Action|
|---|---|
|`GET`| returns all public posts on the server. |

example get response:
``` json
{
  "query": "posts",
  "count": 1023,
  "size": 50,
  "next": "http://service/author/posts?page=5",
  "previous": " http://service/author/posts?page=3",
  "posts": [
    {
      "id": "de305d54-75b4-431b-adb2-eb6b9e546013",
      "title": "A post title about a post about web dev",
      "source": "http://lastplaceigotthisfrom.com/posts/yyyyy",
      "origin": "http://whereitcamefrom.com/posts/zzzzz",
      "description": "This post discusses stuff -- brief",
      "contentType": "text/plain",
      "content": "stuffs",
      "author": {
        "id": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
        "email": "lara@lara.com",
        "bio": "Hi, I am lara",
        "host": "http://127.0.0.1:5454",
        "firstName": "Lara",
        "lastName": "Smith",
        "displayName": "Greg Johnson",
        "url": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
        "github": "http://github.com/gjohnson"
      },
      "categories": [
        "web",
        "tutorial"
      ],
      "count": 1023,
      "size": 50,
      "next": "http://service/posts/{post_id}/comments",
      "comments": [
        {
          "id": "de305d54-75b4-431b-adb2-eb6b9e546013",
          "contentType": "text/plain",
          "comment": "Sick Old English",
          "published": "2015-03-09T13:07:04+00:00",
          "author": {
            "id": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
            "email": "lara@lara.com",
            "bio": "Hi, I am lara",
            "host": "http://127.0.0.1:5454",
            "firstName": "Lara",
            "lastName": "Smith",
            "displayName": "Greg Johnson",
            "url": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
            "github": "http://github.com/gjohnson"
          }
        }
      ],
      "published": "2015-03-09T13:07:04+00:00",
      "visibility": "PUBLIC",
      "visibleTo": [
        "Jeff Dean"
      ],
      "unlisted": true
    }
  ]
}
```


### posts/{post_id} 
|Method|Action|
|---|---|
|`GET`|returns the details of a specific post|

example get response:
```json
{
  "query": "getPost",
  "post": {
    "id": "de305d54-75b4-431b-adb2-eb6b9e546013",
    "title": "A post title about a post about web dev",
    "source": "http://lastplaceigotthisfrom.com/posts/yyyyy",
    "origin": "http://whereitcamefrom.com/posts/zzzzz",
    "description": "This post discusses stuff -- brief",
    "contentType": "text/plain",
    "content": "stuffs",
    "author": {
      "id": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
      "email": "lara@lara.com",
      "bio": "Hi, I am lara",
      "host": "http://127.0.0.1:5454",
      "firstName": "Lara",
      "lastName": "Smith",
      "displayName": "Greg Johnson",
      "url": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
      "github": "http://github.com/gjohnson"
    },
    "categories": [
      "web",
      "tutorial"
    ],
    "count": 1023,
    "size": 50,
    "next": "http://service/posts/{post_id}/comments",
    "comments": [
      {
        "id": "de305d54-75b4-431b-adb2-eb6b9e546013",
        "contentType": "text/plain",
        "comment": "Sick Old English",
        "published": "2015-03-09T13:07:04+00:00",
        "author": {
          "id": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
          "email": "lara@lara.com",
          "bio": "Hi, I am lara",
          "host": "http://127.0.0.1:5454",
          "firstName": "Lara",
          "lastName": "Smith",
          "displayName": "Greg Johnson",
          "url": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
          "github": "http://github.com/gjohnson"
        }
      }
    ],
    "published": "2015-03-09T13:07:04+00:00",
    "visibility": "PUBLIC",
    "visibleTo": [
      "Jeff Dean"
    ],
    "unlisted": true
  }
}

```

### posts/{post_id}/comments
implemented in the `comments()` method.

|Method|Action|
|---|---|
|`GET`| returns a list of comments for the post|
|`POST` | is currently not implemented. Will create a new comment on the post|

example get response:
```json
{
  "query": "comments",
  "count": 1023,
  "size": 50,
  "next": "http://service/posts/{post_id}/comments?page=5",
  "previous": "http://service/posts/{post_id}/comments?page=3",
  "comments": [
    {
      "id": "de305d54-75b4-431b-adb2-eb6b9e546013",
      "contentType": "text/plain",
      "comment": "Sick Old English",
      "published": "2015-03-09T13:07:04+00:00",
      "author": {
        "id": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
        "email": "lara@lara.com",
        "bio": "Hi, I am lara",
        "host": "http://127.0.0.1:5454",
        "firstName": "Lara",
        "lastName": "Smith",
        "displayName": "Greg Johnson",
        "url": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
        "github": "http://github.com/gjohnson"
      }
    }
  ]
}
```

example post body:
```json
{
  "query": "addComment",
  "post": {
    "id": "de305d54-75b4-431b-adb2-eb6b9e546013",
    "contentType": "text/plain",
    "comment": "Sick Old English",
    "published": "2015-03-09T13:07:04+00:00",
    "author": {
      "id": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
      "email": "lara@lara.com",
      "bio": "Hi, I am lara",
      "host": "http://127.0.0.1:5454",
      "firstName": "Lara",
      "lastName": "Smith",
      "displayName": "Greg Johnson",
      "url": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
      "github": "http://github.com/gjohnson"
    }
  }
}
```

## AuthorViewset
Based on ModelViewSet
### /author/ 
|Method|Action|
|---|---|
|`GET` | get a list of all authors on the server.|

example get response:
```json
{
    "count": 3,
    "size": 50,
    "query": "authors",
    "authors": [
        {
            "id": "https://frandzone.herokuapp.com/api/author/fbf337e0-57d9-4f40-bd5b-0671844a0043/",
            "host": "http://frandzone.herokuapp.com/api/",
            "displayName": "",
            "url": "https://frandzone.herokuapp.com/api/author/fbf337e0-57d9-4f40-bd5b-0671844a0043/",
            "github": null
        },
        {
            "id": "https://frandzone.herokuapp.com/api/author/0b7bcbab-afca-45ec-be41-06748078590e/",
            "host": "http://frandzone.herokuapp.com/api/",
            "displayName": "",
            "url": "https://frandzone.herokuapp.com/api/author/0b7bcbab-afca-45ec-be41-06748078590e/",
            "github": null
        },
        {
            "id": "https://frandzone.herokuapp.com/api/author/a374c56d-df13-4147-9906-d3dbb059d79c/",
            "host": "http://frandzone.herokuapp.com/api/",
            "displayName": "",
            "url": "https://frandzone.herokuapp.com/api/author/a374c56d-df13-4147-9906-d3dbb059d79c/",
            "github": null
        }
    ]
}
```


### /author/{author_id}
|Method|Action|
|---|---|
|`GET`| request to get details of a specific author|

example get response:
```json
{
  "id": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
  "email": "lara@lara.com",
  "bio": "Hi, I am lara",
  "host": "http://127.0.0.1:5454",
  "firstName": "Lara",
  "lastName": "Smith",
  "displayName": "Greg Johnson",
  "url": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
  "github": "http://github.com/gjohnson",
  "friends": [
    {
      "id": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
      "email": "lara@lara.com",
      "bio": "Hi, I am lara",
      "host": "http://127.0.0.1:5454",
      "firstName": "Lara",
      "lastName": "Smith",
      "displayName": "Greg Johnson",
      "url": "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
      "github": "http://github.com/gjohnson"
    }
  ]
}
```

### /author/{author_id}/friend
requests handled by the `friend()` method.

|Method|Action|
|---|---|
|`GET`| return all friends of an author|
|`POST`| used to query if a list of authors is a friend of the author specified in the URL parameter|

example post body:
``` json
{
  "query": "friends",
  "author": "author_id",
  "authors": [
    "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
    "http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891"
  ]
}
```

## AreFriendsView
Based on APIView

### /author/<authorid1>/friends/<service2>/author/<authorid2>
|Method|Action|
|---|---|
|`GET` | Is currently not implemented. Used to check if user1 is friends with user2. |
