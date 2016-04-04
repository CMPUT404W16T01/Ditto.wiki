## REST API


All api calls start with: http://ditto-test.herokuapp.com/api

Private api calls require authentication through Django Session Auth or HTTP Basic Auth

###Posts:

####/author/posts

Returns all posts visible to authenticated user
```json
{
    "size": 10,
    "posts": [
        {
            "title": "Randy Public Post",
            "source": "http://ditto-test.herokuapp.com/api/posts/bade2c69-227c-4507-ac04-3017eaccb479",
            "origin": "http://ditto-test.herokuapp.com/api/posts/bade2c69-227c-4507-ac04-3017eaccb479",
            "description": "",
            "contentType": "text/plain",
            "content": "Hello!",
            "author": {
                "id": "efa3cdf9-dd01-4c06-a820-cace2c9bdc89",
                "host": "http://ditto-test.herokuapp.com/",
                "displayName": "Randy Wong",
                "url": "http://ditto-test.herokuapp.com/api/author/efa3cdf9-dd01-4c06-a820-cace2c9bdc89",
                "github": " ",
                "bio": " "
            },
            "comments": [],
            "categories": "",
            "published": "2016-04-02T03:10:53.087908Z",
            "id": "bade2c69-227c-4507-ac04-3017eaccb479",
            "visibility": "PUBLIC"
        },
        {
            "title": "Randy FOAF Post",
            "source": "http://ditto-test.herokuapp.com/api/posts/58cba917-d7b2-4306-9cd9-8e630a2d9293",
            "origin": "http://ditto-test.herokuapp.com/api/posts/58cba917-d7b2-4306-9cd9-8e630a2d9293",
            "description": "",
            "contentType": "text/plain",
            "content": "For FOAF",
            "author": {
                "id": "efa3cdf9-dd01-4c06-a820-cace2c9bdc89",
                "host": "http://ditto-test.herokuapp.com/",
                "displayName": "Randy Wong",
                "url": "http://ditto-test.herokuapp.com/api/author/efa3cdf9-dd01-4c06-a820-cace2c9bdc89",
                "github": " ",
                "bio": " "
            },
            "comments": [],
            "categories": "",
            "published": "2016-04-02T03:11:29.144761Z",
            "id": "58cba917-d7b2-4306-9cd9-8e630a2d9293",
            "visibility": "FOAF"
        },
        ...
    ],
    "query": "posts",
    "count": 6
}
```
####/posts

Returns all public posts on the server

```json
{
    "size": 10,
    "posts": [
        {
            "title": "Randy Public Post",
            "source": "http://ditto-test.herokuapp.com/api/posts/bade2c69-227c-4507-ac04-3017eaccb479",
            "origin": "http://ditto-test.herokuapp.com/api/posts/bade2c69-227c-4507-ac04-3017eaccb479",
            "description": "",
            "contentType": "text/plain",
            "content": "Hello!",
            "author": {
                "id": "efa3cdf9-dd01-4c06-a820-cace2c9bdc89",
                "host": "http://ditto-test.herokuapp.com/",
                "displayName": "Randy Wong",
                "url": "http://ditto-test.herokuapp.com/api/author/efa3cdf9-dd01-4c06-a820-cace2c9bdc89",
                "github": " ",
                "bio": " "
            },
            "comments": [],
            "categories": "",
            "published": "2016-04-02T03:10:53.087908Z",
            "id": "bade2c69-227c-4507-ac04-3017eaccb479",
            "visibility": "PUBLIC"
        },
        ...
    ],
    "query": "posts",
    "count": 4
}
```

####/author/{AUTHOR_ID}/posts
Returns all author's posts visible to current authenticated user
```json
{
    "size": 10,
    "posts": [
        {
            "title": "Randy Public Post",
            "source": "http://ditto-test.herokuapp.com/api/posts/bade2c69-227c-4507-ac04-3017eaccb479",
            "origin": "http://ditto-test.herokuapp.com/api/posts/bade2c69-227c-4507-ac04-3017eaccb479",
            "description": "",
            "contentType": "text/plain",
            "content": "Hello!",
            "author": {
                "id": "efa3cdf9-dd01-4c06-a820-cace2c9bdc89",
                "host": "http://ditto-test.herokuapp.com/",
                "displayName": "Randy Wong",
                "url": "http://ditto-test.herokuapp.com/api/author/efa3cdf9-dd01-4c06-a820-cace2c9bdc89",
                "github": " ",
                "bio": " "
            },
            "comments": [],
            "categories": "",
            "published": "2016-04-02T03:10:53.087908Z",
            "id": "bade2c69-227c-4507-ac04-3017eaccb479",
            "visibility": "PUBLIC"
        }
    ],
    "query": "posts",
    "count": 1
}
```

/posts/{POST_ID}

/posts/{post_id}/comments

###Implemented with sample link to production api:
* All posts on server: [/api/posts/](http://ditto-test.herokuapp.com/api/posts/)
* Posts made by {author_id}: [/api/author/{author_id}/posts/](http://ditto-test.herokuapp.com/api/author/fb8cff3a-f876-44f7-af71-b2e6a042814f/posts/)
* Single post: [/api/posts/{post_id}/](http://ditto-test.herokuapp.com/api/posts/1c2f267d-4f0b-4aa2-9dc6-8ade3c68b44c/)
* Comments for {post_id}: [/api/posts/{post_id}/comments](http://ditto-test.herokuapp.com/api/posts/1c2f267d-4f0b-4aa2-9dc6-8ade3c68b44c/comments/)
* To make friend request /api/friendrequest

###To Be Implemented:
* Posts visible to current user: /api/author/posts
* All friends author_ids of {author_id}: /api/friends/{author_id}
