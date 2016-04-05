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

```json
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
            "comment": "Interesting article!",
            "contentType": "text/plain",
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
###Authors:

####/author and /authors
Returns a list of all authors on the server

```json
{
    "authors": [
        {
            "id": "f28ac645-5a79-4ffb-8727-a12e220d92ad",
            "host": "http://ditto-test.herokuapp.com/",
            "displayName": "Brandon Smolley",
            "url": "http://ditto-test.herokuapp.com/api/author/f28ac645-5a79-4ffb-8727-a12e220d92ad"
        },
        {
            "id": "055641d0-247a-4b72-abe0-2c0085de0cc0",
            "host": "http://ditto-test.herokuapp.com/",
            "displayName": "Michael Stensby",
            "url": "http://ditto-test.herokuapp.com/api/author/055641d0-247a-4b72-abe0-2c0085de0cc0"
        },
        {
            "id": "28794b69-5cbf-4549-9d59-61bcd6a602fe",
            "host": "http://ditto-test.herokuapp.com/",
            "displayName": "JustA Friend",
            "url": "http://ditto-test.herokuapp.com/api/author/28794b69-5cbf-4549-9d59-61bcd6a602fe"
        },
        {
            "id": "964c988c-3446-42c4-9daa-fb63cc03f8fc",
            "host": "http://ditto-test.herokuapp.com/",
            "displayName": "FriendOf Friend",
            "url": "http://ditto-test.herokuapp.com/api/author/964c988c-3446-42c4-9daa-fb63cc03f8fc"
        },
        {
            "id": "8e53c628-96d6-4c72-92f7-369e80e3d75a",
            "host": "http://ditto-test.herokuapp.com/",
            "displayName": "Randy Wong",
            "url": "http://ditto-test.herokuapp.com/api/author/8e53c628-96d6-4c72-92f7-369e80e3d75a"
        }
    ]
}
```

####/author/{author_id}
Returns the specified authors profile
```json
{
    "id": "f28ac645-5a79-4ffb-8727-a12e220d92ad",
    "host": "http://ditto-test.herokuapp.com/",
    "displayName": "Brandon Smolley",
    "url": "http://ditto-test.herokuapp.com/api/author/f28ac645-5a79-4ffb-8727-a12e220d92ad",
    "github": " ",
    "bio": " ",
    "friends": [
        "8e53c628-96d6-4c72-92f7-369e80e3d75a",
        "00014cd4-d94e-42e4-93d2-a9c3a467ee7b"
    ]
}
```
###Friends:

####/friends/{author_id}

Returns a list of uuid's of authors friends
```json
{
    "authors": [
        "f28ac645-5a79-4ffb-8727-a12e220d92ad"
    ],
    "query": "friends"
}

```

####/friends/{author_id1}/{author_id2}

Returns status of two author_ids (friends or not)
```json
{
    "authors": [
        "8e53c628-96d6-4c72-92f7-369e80e3d75a",
        "f28ac645-5a79-4ffb-8727-a12e220d92ad"
    ],
    "friends": true,
    "query": "friends"
}
```
 ####POST to http://service/friends/{author_id}
Returns authors from list who are friends

```json
{
	"query":"friends",
	"author":"<authorid>",
	# Array of Author UUIDs
	"authors": [
	    "de305d54-75b4-431b-adb2-eb6b9e546013",
		"ae345d54-75b4-431b-adb2-fb6b9e547891",
  	]
}
```

Returns:

```json
{
    "author": "8e53c628-96d6-4c72-92f7-369e80e3d75a",
    "authors": [],
    "query": "friends"
}
```
####/friendrequest

POST to this api to send a friend request

```json
{
	"query":"friendrequest",
	"author": {
		"id":"de305d54-75b4-431b-adb2-eb6b9e546013",
		"host":"http://127.0.0.1:5454/",
		"displayName":"Greg Johnson"
	},
	"friend": {
		"id":"de305d54-75b4-431b-adb2-eb6b9e637281",
		"host":"http://127.0.0.1:5454/",
		"displayName":"Lara Croft",
		"url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e"
	}
}
```
