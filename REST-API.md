## REST API

###Implemented with sample link to production api:
* All posts on server: [/api/posts/](http://ditto-test.herokuapp.com/api/posts/)
* Posts made by {author_id}: [/api/author/{author_id}/posts/](http://ditto-test.herokuapp.com/api/author/fb8cff3a-f876-44f7-af71-b2e6a042814f/posts/)
* Single post: [/api/posts/{post_id}/](http://ditto-test.herokuapp.com/api/posts/1c2f267d-4f0b-4aa2-9dc6-8ade3c68b44c/)
* Comments for {post_id}: [/api/posts/{post_id}/comments](http://ditto-test.herokuapp.com/api/posts/1c2f267d-4f0b-4aa2-9dc6-8ade3c68b44c/comments/)

-
###To Be Implemented:
* Posts visible to current user: /api/author/posts
* All friends author_ids of {author_id}: /api/friends/{author_id}
* To make friend request /api/friendrequest