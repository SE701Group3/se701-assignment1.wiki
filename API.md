# /api/post<br>
Method: GET<br>
Purpose: Use this API to load all posts stored on the server.<br>

Return Parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|posts|(array of next)|A list of posts with the following fields:|
|post.id|Integer|The post id|
|post.title|String|The post title|
|post.body|String|The post body|
|post.date_created|String of ISO time|The local time of the user when this post was created|
|post.upvotes_clap|Int|The number of clap upvotes this post has|
|post.upvotes_laugh|Int|The number of laugh upvotes this post has|
|post.upvotes_sad|Int|The number of sad upvotes this post has|
|message (optional)|String|Contains error message (if applicable)|

_Example_:<br>
GET /api/post

Response:<br>
```
{
   "posts": [
    {
      "id": 426,
      "title": "...",
      "body": "...",
      "date_created": "2020-03-12T03:26:09.094Z"
      "upvotes_clap": 2,
      "upvotes_laugh": 4,
      "upvotes_sad": 0
    }
  ]
}
```


# /api/post/create<br>
Method : POST<br>
Purpose: Use this API to transmit a new post to the server.<br>

Send parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|title|String|The title of the post|
|body|String|The body of the post.|
|sender_created_at|String of ISO time|The local time of the user when this post was created|

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|id|Int|ID of the created post|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
POST /api/post/create<br>

Body:<br>
```
{
  "title": "First post",
  "body": "Hello world!",
  "sender_created_at" : "2020-03-12T03:26:09.094Z"
}
```

Response:<br>
```
{
  "id": 1,
  "message": "ok"
}
```

# /api/post/{id}<br>
Method : GET<br>
Purpose: Use this API to fetch a single post in detail, including it's comments.<br>

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|id|Integer|The selected post's ID|
|title|String|The title of the selected post|
|body|String|The body of the selected post|
|date_created|String of ISO time|The local time of the user when the post is created|
|upvotes_clap|Int|The number of clap upvotes this post has|
|upvotes_laugh|Int|The number of laugh upvotes this post has|
|upvotes_sad|Int|The number of sad upvotes this post has|
|comments|array of next|A list of comments with the following fields:|
|comments.id|Integer|The comment ID|
|comments.body|String|The body of the comment|
|comments.date_created|String of ISO time|The local time of the user when the comment is created|
|comment.children|Array of comment objects|A list of comment objects in response to a comment|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
GET /api/post/{id}<br>

Response:<br>
```
{
   "id": 426,
   "title": "...",
   "body": "....",
   "date_created": "2020-03-12T03:26:09.094Z",
   "upvotes_clap": 2,
   "upvotes_laugh": 10,
   "upvotes_sad": 0,
   "comments": [
    {
      "id": 1,
      "body": "....",
      "date_created": "2020-03-12T07:54:15.094Z",
      "children": [array of comment objects]
    }
  ]
}
```

# /api/post/{id}<br>
Method : PUT<br>
Purpose: Use this API to update an existing post.<br>
Not all fields will be editable(date_created,id) and will be simply be used for verifying the correct post has been selected.

Send parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|id|Integer|The selected post's ID|
|title|String|The title of the selected post|
|body|String|The body of the selected post|
|date_created|String of ISO time|The local time of the user when the post is created|

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
PUT /api/post/{id}<br>

Body:<br>
```
{
   "id": 426,
   "title": "...",
   "body": "....",
   "date_created": "2020-03-12T03:26:09.094Z",
}
```

Response:<br>
```
{
  "message": "..."
}
```



# /api/post/{id}/comment<br>
Method : POST<br>
Purpose: Use this API to transmit a new comment to the server.<br>

Send parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|parent_id (optional)|Integer|The ID of the parent comment (if applicable)|
|body|String|The body of the comment.|
|sender_created_at|String of ISO time|The local time of the user when this comment was created|

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
POST /api/post/{id}/comment<br>

Body:<br>
```
{
  "parent_id": 11,
  "body": "Bye world!",
  "sender_created_at" : "2020-03-12T03:26:09.094Z"
}
```

Response:<br>
```
{
  "message": "..."
}
```
# /api/post/{id}/upvote<br>
Method : PUT<br>
Purpose: Use this API to upvote an existing post.<br>


Send parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|id|Integer|The selected post's ID|
|date_created|String of ISO time|The local time of the user when the post is created|
|upvote_type|String|The upvote type;"clap","laugh","sad"|
|upvote|Bool|Whether this is an upvote or a downvote. True-upvote,False-downvote|


Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
PUT /api/post/{id}/upvote<br>

Body:<br>
```
{
   "id": 426,
   "date_created": "2020-03-12T03:26:09.094Z",
   "upvote_type": "clap",
   "upvote": True
}
```

Response:<br>
```
{
  "message": "..."
}
```