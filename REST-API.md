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

####/posts/{POST_ID}

Returns a single post and it's comments

```json
{
    "title": "PLEASE CLAP",
    "source": "http://ditto-test.herokuapp.com/api/posts/b771997d-274a-4205-8d0c-1f0b4122edc9",
    "origin": "http://ditto-test.herokuapp.com/api/posts/b771997d-274a-4205-8d0c-1f0b4122edc9",
    "description": "JEB! Bush died for our sins",
    "contentType": "text/x-markdown",
    "content": "<p><img src=\"https://media.giphy.com/media/3o6gb36N0a66kt1fNu/giphy.gif\" alt=\"\" /></p>\n",
    "author": {
        "id": "8e53c628-96d6-4c72-92f7-369e80e3d75a",
        "host": "http://ditto-test.herokuapp.com/",
        "displayName": "Randy Wong",
        "url": "http://ditto-test.herokuapp.com/api/author/8e53c628-96d6-4c72-92f7-369e80e3d75a",
        "github": " itstristan",
        "bio": " "
    },
    "comments": [],
    "categories": "",
    "published": "2016-04-05T00:06:59.317116Z",
    "id": "b771997d-274a-4205-8d0c-1f0b4122edc9",
    "visibility": "PUBLIC"
}
```
####/posts/{post_id}/comments

Returns a single posts' comments

'''json
{
    "size": 10,
    "comments": [
        {
            "author": {
                "id": "8e53c628-96d6-4c72-92f7-369e80e3d75a",
                "host": "ditto-test.herokuapp.com",
                "displayName": "Randy Wong",
                "url": "http://ditto-test.herokuapp.com/api/author/8e53c628-96d6-4c72-92f7-369e80e3d75a",
                "github": "http://github.com/ "
            },
            "comment": "<p><img src=\"http://www.catgifpage.com/gifs/310.gif\" alt=\"\" /></p>\n",
            "contentType": "text/x-markdown",
            "id": "348683b7-8aa4-4a4b-9bd2-363aae1dbd49",
            "published": "2016-04-05T00:04:57.035505Z"
        },
        {
            "author": {
                "id": "8e53c628-96d6-4c72-92f7-369e80e3d75a",
                "host": "ditto-test.herokuapp.com",
                "displayName": "Randy Wong",
                "url": "http://ditto-test.herokuapp.com/api/author/8e53c628-96d6-4c72-92f7-369e80e3d75a",
                "github": "http://github.com/ "
            },
            "comment": "Neural networks are really cool!",
            "contentType": "text/plain",
            "id": "06bbe121-4b41-4ef9-b008-963a15109e7f",
            "published": "2016-04-05T00:04:16.164668Z"
        }
    ],
    "query": "comments",
    "count": 2
}
```

###Implemented with sample link to production api:
* All posts on server: [/api/posts/](http://ditto-test.herokuapp.com/api/posts/)
* Posts made by {author_id}: [/api/author/{author_id}/posts/](http://ditto-test.herokuapp.com/api/author/fb8cff3a-f876-44f7-af71-b2e6a042814f/posts/)
* Single post: [/api/posts/{post_id}/](http://ditto-test.herokuapp.com/api/posts/1c2f267d-4f0b-4aa2-9dc6-8ade3c68b44c/)
* Comments for {post_id}: [/api/posts/{post_id}/comments](http://ditto-test.herokuapp.com/api/posts/1c2f267d-4f0b-4aa2-9dc6-8ade3c68b44c/comments/)
* To make friend request /api/friendrequest

###To Be Implemented:
* Posts visible to current user: /api/author/posts
* All friends author_ids of {author_id}: /api/friends/{author_id}
