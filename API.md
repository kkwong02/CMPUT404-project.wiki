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


### posts/{post_id} 
|Method|Action|
|---|---|
|`GET`|returns the details of a specific post|


### posts/{post_id}/comments
implemented in the `comments()` method.

|Method|Action|
|---|---|
|`GET`| returns a list of comments for the post|
|`POST` | is currently not implemented. Will create a new comment on the post|

## AuthorViewset
Based on ModelViewSet
### /author/ 
|Method|Action|
|---|---|
|`GET` | get a list of all authors on the server.|


### /author/{author_id}
|Method|Action|
|---|---|
|`GET`| request to get details of a specific author|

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
