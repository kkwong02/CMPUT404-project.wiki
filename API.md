# API Documentation

The API is built using the DjangoRestFramework using generic ViewSet. 

The `list()` method of the class is used to return a list of all objects, `retrieve()` for a single object specified by the id in the url, and `create()` for creating a new object. These methods are left as the default of the parent class unless otherwise specified. For more information see the [django-rest-framework documentation.](https://www.django-rest-framework.org/api-guide/viewsets/)

## Authentication
Authentication is required for all API requests. This is done using basic authentication. 

`Authorization: Basic base64_encoded_credentials`

For any endpoints where a specific user must be authenticated, a additional header, X-User must be included.
`X-User: url_of_user`

## PostViewSet
Base on `ReadOnlyModelViewset`

The view for endpoints `/posts`, `/posts/{post_id}`, `posts/{post_id}/comments`.

### posts/
|Method|Action|
|---|---|
|`GET`| returns all public posts on the server. |

example response:
200 OK
``` json
{
  "count": 3,
  "size": 50,
  "query": "posts",
  "posts": [
    {
      "id": "be5fc2ca-e9b0-4793-a1b5-5b1974b6d720",
      "title": "tv",
      "source": "https://young-plains-33934.herokuapp.com/posts/be5fc2ca-e9b0-4793-a1b5-5b1974b6d720",
      "origin": "https://young-plains-33934.herokuapp.com/posts/be5fc2ca-e9b0-4793-a1b5-5b1974b6d720",
      "description": "test",
      "contentType": "text/markdown",
      "content": "! [Image](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTMsU1kW0n_cT5lF8ylhwyjLCZ4QV49q0CMwrC5svVJklHUr0m3)\r\n\r\n![what](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTMsU1kW0n_cT5lF8ylhwyjLCZ4QV49q0CMwrC5svVJklHUr0m3)",
      "author": {
        "id": "http://frandzone.herokuapp.com/api/author/f4f392b8-3dd5-453e-8abb-395c82a5c1c4",
        "host": "http://frandzone.herokuapp.com/",
        "displayName": "carrol",
        "url": "http://frandzone.herokuapp.com/api/author/f4f392b8-3dd5-453e-8abb-395c82a5c1c4",
        "github": null
      },
      "categories": [],
      "comments": [],
      "published": "2019-03-29T17:44:08.343492Z",
      "visibility": "Public",
      "visibleTo": [],
      "unlisted": false
    },
    {
      "id": "53ec6f9a-2148-465e-988b-9534315ec94d",
      "title": "title",
      "source": "https://young-plains-33934.herokuapp.com/posts/53ec6f9a-2148-465e-988b-9534315ec94d",
      "origin": "https://young-plains-33934.herokuapp.com/posts/53ec6f9a-2148-465e-988b-9534315ec94d",
      "description": "what is description for?",
      "contentType": "text/plain",
      "content": "contents adskj fdslajf sdakljf dsa",
      "author": {
        "id": "http://frandzone.herokuapp.com/api/author/4dfcf759-73bf-4433-81ac-ee42bf57b1ce",
        "host": "http://frandzone.herokuapp.com/",
        "displayName": "johndoe",
        "url": "http://frandzone.herokuapp.com/api/author/4dfcf759-73bf-4433-81ac-ee42bf57b1ce",
        "github": null
      },
      "categories": [],
      "comments": [],
      "published": "2019-03-29T17:44:08.449047Z",
      "visibility": "Public",
      "visibleTo": [],
      "unlisted": false
    },
    {
      "id": "b701f3f5-2c04-4c47-981b-03443815d1fa",
      "title": "Public post",
      "source": "https://young-plains-33934.herokuapp.com/posts/b701f3f5-2c04-4c47-981b-03443815d1fa",
      "origin": "https://young-plains-33934.herokuapp.com/posts/b701f3f5-2c04-4c47-981b-03443815d1fa",
      "description": "test",
      "contentType": "text/plain",
      "content": "test",
      "author": {
        "id": "http://frandzone.herokuapp.com/api/author/f4f392b8-3dd5-453e-8abb-395c82a5c1c4",
        "host": "http://frandzone.herokuapp.com/",
        "displayName": "carrol",
        "url": "http://frandzone.herokuapp.com/api/author/f4f392b8-3dd5-453e-8abb-395c82a5c1c4",
        "github": null
      },
      "categories": [],
      "comments": [],
      "published": "2019-03-29T17:44:08.471013Z",
      "visibility": "Public",
      "visibleTo": [],
      "unlisted": false
    }
  ]
}
```


### posts/{post_id} 
|Method|Action|
|---|---|
|`GET`|returns the details of a specific post|


example GET http://frandzone.herokuapp.com/api/posts/7eb2b66a-8542-4a56-8047-f2a6e7525445:
```json
{
  "id": "7eb2b66a-8542-4a56-8047-f2a6e7525445",
  "title": "Test Post",
  "source": "",
  "origin": "",
  "description": "test",
  "contentType": "text/plain",
  "content": "Hello world",
  "author": {
    "id": "http://frandzone.herokuapp.com/api/author/b277b725-2964-486f-962e-6edd22358d0d",
    "host": "http://frandzone.herokuapp.com/",
    "displayName": "frandly-admin",
    "url": "http://frandzone.herokuapp.com/api/author/b277b725-2964-486f-962e-6edd22358d0d",
    "github": null
  },
  "categories": [],
  "comments": [
    {
      "id": "5df292cb-1f9c-475d-b5a0-a97a4c0ed727",
      "contentType": "text/plain",
      "comment": "I comment my own stuff",
      "published": "2019-03-29T17:53:02.931432Z",
      "author": {
        "id": "http://frandzone.herokuapp.com/api/author/b277b725-2964-486f-962e-6edd22358d0d",
        "host": "http://frandzone.herokuapp.com/",
        "displayName": "frandly-admin",
        "url": "http://frandzone.herokuapp.com/api/author/b277b725-2964-486f-962e-6edd22358d0d",
        "github": null
      }
    },
    {
      "id": "d8c7b631-e1c8-45ae-a555-5d923835bbd0",
      "contentType": "text/plain",
      "comment": "i comment again",
      "published": "2019-03-29T17:53:14.960149Z",
      "author": {
        "id": "http://frandzone.herokuapp.com/api/author/b277b725-2964-486f-962e-6edd22358d0d",
        "host": "http://frandzone.herokuapp.com/",
        "displayName": "frandly-admin",
        "url": "http://frandzone.herokuapp.com/api/author/b277b725-2964-486f-962e-6edd22358d0d",
        "github": null
      }
    }
  ],
  "published": "2019-03-29T17:44:52.807511Z",
  "visibility": "Public",
  "visibleTo": [],
  "unlisted": false
}
```

### posts/{post_id}/comments
implemented in the `comments()` method.

|Method|Action|
|---|---|
|`GET`| returns a list of comments for the post|
|`POST` | is currently not implemented. Will create a new comment on the post|

example GET http://frandzone.herokuapp.com/api/posts/7eb2b66a-8542-4a56-8047-f2a6e7525445/comments:
200 OK
```json
{
  "count": 2,
  "size": 50,
  "query": "comments",
  "comments": [
    {
      "id": "5df292cb-1f9c-475d-b5a0-a97a4c0ed727",
      "contentType": "text/plain",
      "comment": "I comment my own stuff",
      "published": "2019-03-29T17:53:02.931432Z",
      "author": {
        "id": "http://frandzone.herokuapp.com/api/author/b277b725-2964-486f-962e-6edd22358d0d",
        "host": "http://frandzone.herokuapp.com/",
        "displayName": "frandly-admin",
        "url": "http://frandzone.herokuapp.com/api/author/b277b725-2964-486f-962e-6edd22358d0d",
        "github": null
      }
    },
    {
      "id": "d8c7b631-e1c8-45ae-a555-5d923835bbd0",
      "contentType": "text/plain",
      "comment": "i comment again",
      "published": "2019-03-29T17:53:14.960149Z",
      "author": {
        "id": "http://frandzone.herokuapp.com/api/author/b277b725-2964-486f-962e-6edd22358d0d",
        "host": "http://frandzone.herokuapp.com/",
        "displayName": "frandly-admin",
        "url": "http://frandzone.herokuapp.com/api/author/b277b725-2964-486f-962e-6edd22358d0d",
        "github": null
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
    "comment": "Supppp",
    "published": "2015-03-09T13:07:04+00:00",
    "author": {
      "id": "http://frandzone.herokuapp.com/api/author/de305d54-75b4-431b-adb2-eb6b9e546013",
      "email": "moi@gmail.com",
      "bio": "nihao",
      "host": "http://frandzone.herokuapp.com/",
      "firstName": "Moi",
      "lastName": "Toi",
      "displayName": "moi",
      "url": "http://frandzone.herokuapp.com/api/author/author/de305d54-75b4-431b-adb2-eb6b9e546013",
      "github": "http://github.com/moi"
    }
  }
}

```
response:
200 OK
```json
{
  "query": "addComment",
  "type": true,
  "message": "Comment added"
}

```

## AuthorViewset
Based on ModelViewSet
### /author 
|Method|Action|
|---|---|
|`GET` | get a list of all authors on the server.|

example GET http://frandzone.herokuapp.com/api/author:
```json
{
  "count": 2,
  "size": 50,
  "query": "authors",
  "authors": [
    {
      "id": "http://frandzone.herokuapp.com/api/author/dd8454c4-7249-48a9-8cc2-09ba4aa41976",
      "host": "http://frandzone.herokuapp.com/",
      "displayName": "cmput404team10",
      "url": "http://frandzone.herokuapp.com/api/author/dd8454c4-7249-48a9-8cc2-09ba4aa41976",
      "github": null
    },
    {
      "id": "http://frandzone.herokuapp.com/api/author/b277b725-2964-486f-962e-6edd22358d0d",
      "host": "http://frandzone.herokuapp.com/",
      "displayName": "frandly-admin",
      "url": "http://frandzone.herokuapp.com/api/author/b277b725-2964-486f-962e-6edd22358d0d",
      "github": null
    }
  ]
}
```


### /author/{author_id}
|Method|Action|
|---|---|
|`GET`| request to get details of a specific author|

example GET http://frandzone.herokuapp.com/api/author/dd8454c4-7249-48a9-8cc2-09ba4aa41976:
```json
{
  "id": "http://frandzone.herokuapp.com/api/author/dd8454c4-7249-48a9-8cc2-09ba4aa41976",
  "host": "http://frandzone.herokuapp.com/",
  "displayName": "cmput404team10",
  "url": "http://frandzone.herokuapp.com/api/author/dd8454c4-7249-48a9-8cc2-09ba4aa41976",
  "github": null
}
```

### /author/{author_id}/friends
requests handled by the `FriendsView` class.

|Method|Action|
|---|---|
|`GET`| return all friends of an author|
|`POST`| used to query if a list of authors is a friend of the author specified in the URL parameter|

example GET http://frandzone.herokuapp.com/api/author/dd8454c4-7249-48a9-8cc2-09ba4aa41976/friends: 
```json
{
  "query": "friends",
  "authors": []
}
```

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
response:
200 OK
```json
{
  "query": "friends",
  "author": "author_id",
  "authors": []
}
```

### /author/{author_id}/posts
Required the X-User header.

|Method|Action|
|---|---|
|`GET`| Returns posts posted by {author_id} that are visible to user specified in X-User |

Example responses

`GET http://localhost:8000/api/author/bce6b38b-591d-4ca7-9c8e-96b50bf58cce/posts`

```
X-User: http://localhost:8000/api/author/b3fb9707-ab83-4d03-a2f3-5449ff769008
```
``` json
{
  "count": 2,
  "size": 50,
  "query": "posts",
  "posts": [{
    "id": "a9881828-23c5-41c1-a1d9-171ae532fb1f",
    "title": "I have no frands",
    "source": "http://localhost:8000/api/posts/a9881828-23c5-41c1-a1d9-171ae532fb1f",
    "origin": "http://localhost:8000/api/posts/a9881828-23c5-41c1-a1d9-171ae532fb1f",
    "description": "food",
    "contentType": "text/plain",
    "content": "sldkfjsdlkfjsdlkfj",
    "author": {
      "id": "http://localhost:8000/api/author/bce6b38b-591d-4ca7-9c8e-96b50bf58cce",
      "host": "http://localhost:8000/api/",
      "firstName": "",
      "lastName": "",
      "displayName": "quacklet",
      "url": "http://localhost:8000/api/author/bce6b38b-591d-4ca7-9c8e-96b50bf58cce",
      "github": null
    },
    "categories": [],
    "comments": [],
    "published": "2019-04-04T19:23:50.256738Z",
    "visibility": "Private",
    "visibleTo": ["quacker"],
    "unlisted": false
  },...
}

```

## AuthorPostView

## /author/posts
|Method|Action|
|---|---|
|`GET`| Returns posts visible to user specified in X-User |
|`POST`| Creates a new post with author specified in X-User. The author specified must match the author in the post body. |

### Examples
Both examples below use the following value for X-User:
```
X-User: http://localhost:8000/api/author/b3fb9707-ab83-4d03-a2f3-5449ff769008
```

#### GET request response
``` 
200 OK
{
  "count": 5,
  "size": 50,
  "query": "posts",
  "posts": [{
    "id": "2d329434-96d8-46e8-835a-084d0482d5b6",
    "title": "sdkjfsdkjf",
    "source": "http://localhost:8000/api/posts/2d329434-96d8-46e8-835a-084d0482d5b6",
    "origin": "http://localhost:8000/api/posts/2d329434-96d8-46e8-835a-084d0482d5b6",
    "description": "sdfsdf",
    "contentType": "text/plain",
    "content": "sdfsdfksddosdif",
    "author": {
      "id": "http://localhost:8000/api/author/b3fb9707-ab83-4d03-a2f3-5449ff769008",
      "host": "http://localhost:8000/api/",
      "firstName": "",
      "lastName": "",
      "displayName": "quacker",
      "url": "http://localhost:8000/api/author/b3fb9707-ab83-4d03-a2f3-5449ff769008",
      "github": null
    },
    "categories": [],
    "comments": [],
    "published": "2019-04-04T21:16:38.624046Z",
    "visibility": "Public",
    "visibleTo": [],
    "unlisted": false
  },...
}
```

#### Post Example:

Post body
``` json
{
"query": "createPost",
"post": {
    "id": "069cc2ae-d9da-45e5-9604-9f133a2184fa",
    "title": "Some post about chickens",
    "source": "http://testhost.com/api/posts/069cc2ae-d9da-45e5-9604-9f133a2184fa",
    "origin": "http://testhost.com/api/posts/069cc2ae-d9da-45e5-9604-9f133a2184fa",
    "description": "ducks",
    "contentType": "text/plain",
    "content": "quack",
    "author": {
        "id": "http://testhost.com/api/posts/e31408a5-7ed4-41c2-bdc2-3cf8cdfc2e0c",
        "host": "http://testhost.com/api/",
        "firstName": "",
        "lastName": "",
        "displayName": "alien",
        "url": "http://testhost.com/api/posts/e31408a5-7ed4-41c2-bdc2-3cf8cdfc2e0c",
        "github": null
    },
    "categories": [],
    "comments": [],
    "published": "2019-04-04T03:38:39.886652Z",
    "visibility": "Public",
    "visibleTo": [],
    "unlisted": false
    }
}
```

Response:
```json
200 OK
{
    "message": "Post created", 
    "query": "createPost", 
    "type": true
}
```


## AreFriendsView
Based on APIView

### /author/<authorid1>/friends/<authorid2>
|Method|Action|
|---|---|
|`GET` | Used to check if user1 is friends with user2. |
```
{
  "query": "friends",
  "friends": true,
  "authors": [
    "http://frandzone.herokuapp.com/api/author/17b227f6-e7c7-4618-96fd-f1c447517520",
    "http://frandzone.herokuapp.com/api/author/da525e9d-ed3c-4167-95b3-771590c47041"
  ]
}
```


## FriendRequestView
Based on APIView

### /friendrequest
|Method|Action|
|---|---|
|`GET` | Method is not allowed
|`POST` | used to send a friend request to a user on another server

example post body:

```
{
  "query": "friendrequest",
  "author": {
    "id": "https://young-plains-33934.herokuapp.com/api/author/5d342a2d-19f0-4b8f-8634-e0745ac24a93",
    "host": "https://young-plains-33934.herokuapp.com/",
    "displayName": "Greg Johnson",
    "id": "https://young-plains-33934.herokuapp.com/api/author/5d342a2d-19f0-4b8f-8634-e0745ac24a93"
  },
  "friend": {
    "id": "https://frandzone.herokuapp.com/api/author/aa546a8f-ad00-479c-becb-e958ad06c5df/",
    "host": "https://frandzone.herokuapp.com",
    "displayName": "Lara Croft",
    "id": "https://frandzone.herokuapp.com/api/author/aa546a8f-ad00-479c-becb-e958ad06c5df/",
  }
}

```
response:
```
200 OK
{
  "query": "friendrequest",
  "sucess": true,
  "message": "Friend request sent"
}
```