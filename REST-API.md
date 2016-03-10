## REST API

###Implemented:
* All public posts on server: /api/posts
* Posts visible to current user: /api/author/posts
* Posts made by {author_id} visible to current user: /api/author/{author_id}/posts
* Single post: /api/posts/{post_id}
* Comments for {post_id}: /api/posts/{post_id}/comments

-
###To Be Implemented:
* All friends author_ids of {author_id}: /api/friends/{author_id}
* To make friend request /api/friendrequest