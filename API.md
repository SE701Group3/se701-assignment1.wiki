# Posts
## Get All Posts<br>
Endpoint: `/api/posts`<br>
Method  : GET<br>
Purpose : Use this API to load all posts stored on the server.<br>

Return Parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|post|(array of next)|A list of posts with the following fields:|
|post._id|String|The post id|
|post.title|String|The post title|
|post.body|String|The post body|
|post.upvotes_clap|Number|The number of clap upvotes this post has|
|post.upvotes_laugh|Number|The number of laugh upvotes this post has|
|post.upvotes_sad|Number|The number of sad upvotes this post has|
|post.date_created|String of ISO time|The local time of the user when this post was created|
|message (optional)|String|Contains error message (if applicable)|

_Example_:<br>
`GET /api/posts`

Response:<br>
```
{
   "post": [
    {
       "upvotes_clap": 1,
        "upvotes_laugh": 0,
        "upvotes_sad": 1,
        "children": [],
        "_id": "5e82fb3f6772ac04a0cba002",
        "comment_id": [
            "5e8352666772ac04a0cba003",
            "5e8352736772ac04a0cba004",
            "5e8352876772ac04a0cba005",
            "5e83529b6772ac04a0cba006"
        ],
        "title": "......",
        "body": "..........",
        "date_created": "2020-03-31T08:11:43.491Z",
        "updatedAt": "2020-03-31T14:24:27.479Z",
        "__v": 0
    }
  ]
}
```
Status codes:<br>

`200 OK`: Occurs when all posts have been found and returned in the response<br>

`500 Internal Server Error`: Occurs when the request was unsuccessful<br>

## New Post
Endpoint: `/api/posts`<br>
Method  : POST<br>
Purpose : Use this API to transmit a new post to the server.<br>

Send parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|title|String|The title of the post|
|body|String|The body of the post.|

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|post|(array of next)|A list of posts with the following fields:|
|post._id|String|The post id|
|post.title|String|The post title|
|post.body|String|The post body|
|post.upvotes_clap|Number|The number of clap upvotes this post has|
|post.upvotes_laugh|Number|The number of laugh upvotes this post has|
|post.upvotes_sad|Number|The number of sad upvotes this post has|
|post.date_created|String of ISO time|The local time of the user when this post was created|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
`POST /api/posts`<br>

Body:<br>
```
{
  "title": "First post",
  "body": "Hello world!"
}
```

Response:<br>
```
{
  "post": [
    {
      "upvotes_clap": 0,
    "upvotes_laugh": 0,
    "upvotes_sad": 0,
    "children": [],
    "_id": "5e9403f0b7e89d63ace02ee6",
    "title": "Testing",
    "body": "Testing :)",
    "date_created": "2020-04-13T06:17:20.301Z",
    "updatedAt": "2020-04-13T06:17:20.301Z",
    "__v": 0
    }
  ]
}
```
Status codes:<br>

`201 Created`: Occurs when the new post is successfully created and saved to MongoDB<br>

`400 Bad Request`: Occurs when request is missing information<br>

## Get Single Post
Endpoint: `/api/posts/{id}`<br>
Method  : GET<br>
Purpose : Use this API to fetch a single post in detail, including it's comments.<br>

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|_id|String|The selected post's ID|
|title|String|The title of the selected post|
|body|String|The body of the selected post|
|date_created|String of ISO time|The local time of the user when the post is created|
|upvotes_clap|Number|The number of clap upvotes this post has|
|upvotes_laugh|Number|The number of laugh upvotes this post has|
|upvotes_sad|Number|The number of sad upvotes this post has|
|comments|array of next|A list of comments with the following fields:|
|comments._id|String|The comment ID|
|comments.body|String|The body of the comment|
|comments.date_created|String of ISO time|The local time of the user when the comment is created|
|comment.children|Array of comment objects|A list of comment objects in response to a comment|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
`GET /api/posts/426`<br>

Response:<br>
```
{
    "_id": "5e9403f0b7e89d63ace02ee6",
    "title": "Testing",
    "body": "Testing :)",
    "upvotes_clap": 1,
    "upvotes_laugh": 1,
    "upvotes_sad": 1,
    "date_created": "2020-04-13T06:17:20.301Z",
    "comments": [
        {
            "children": [
                {
                    "children": [],
                    "_id": "5e9415b4b7e89d63ace02ee8",
                    "parentID": "5e9415a9b7e89d63ace02ee7",
                    "body": "hah! Congrats man",
                    "date_created": "2020-04-13T07:33:08.942Z",
                    "updatedAt": "2020-04-13T07:33:08.942Z",
                    "__v": 0
                },
                {
                    "children": [],
                    "_id": "5e941601b7e89d63ace02ee9",
                    "parentID": "5e9415a9b7e89d63ace02ee7",
                    "body": "lol",
                    "date_created": "2020-04-13T07:34:25.095Z",
                    "updatedAt": "2020-04-13T07:34:25.095Z",
                    "__v": 0
                }
            ],
            "_id": "5e9415a9b7e89d63ace02ee7",
            "parentID": "5e9403f0b7e89d63ace02ee6",
            "body": "Hey it's working",
            "date_created": "2020-04-13T07:32:57.701Z",
            "updatedAt": "2020-04-13T07:34:25.108Z",
            "__v": 0
        }
    ]
}
```
Status codes:<br>

`200 OK`: Occurs when specific post has been found and returned in the response<br>

`404 Not Found`: Occurs when requested post doesn't exist<br>

## Update Post
Endpoint: `/api/posts/{id}`<br>
Method  : PUT<br>
Purpose : Use this API to update an existing post.<br>
Not all fields will be editable(date_created,id) and will be simply be used for verifying the correct post has been selected.

Send parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|title|String|The title of the selected post|
|body|String|The body of the selected post|

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
`PUT /api/posts/b264784c`<br>

Body:<br>
```
{
   "title": "...",
   "body": "...."
}
```

Response:<br>
```
{
  "message": "..."
}
```
Status codes:<br>

`200 OK`: Occurs when specific post has been updated<br>

`400 Bad Request`: Occurs when request is missing information<br>

`404 Not Found`: Occurs when requested post doesn't exist<br>

## Delete Post
Endpoint: `/api/posts/{id}`<br>
Method  : DELETE<br>
Purpose : Use this API to delete an existing post.<br>

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
`DELETE /api/posts/b742685b`<br>

Response:<br>
```
{
  "message": "..."
}
```
Status codes:<br>

`200 OK`: Occurs when specific post has been deleted<br>

`404 Not Found`: Occurs when requested post doesn't exist<br>

## Upvote Post
Endpoint: `/api/posts/{id}/upvote`<br>
Method  : PUT<br>
Purpose : Use this API to upvote an existing post.<br>

Send parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|_id|String|The selected post's ID|
|upvote_type|String|The upvote type;"clap","laugh","sad"|
|upvote|Bool|Whether this is an upvote or a downvote. 'true'-upvote, 'false'-downvote|

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|_id|String|The selected post's ID|
|title|String|The title of the selected post|
|body|String|The body of the selected post|
|date_created|String of ISO time|The local time of the user when the post is created|
|upvotes_clap|Number|The number of clap upvotes this post has|
|upvotes_laugh|Number|The number of laugh upvotes this post has|
|upvotes_sad|Number|The number of sad upvotes this post has|
|comments|array of next|A list of comments with the following fields:|
|comments._id|String|The comment ID|
|comments.body|String|The body of the comment|
|comments.date_created|String of ISO time|The local time of the user when the comment is created|
|comment.children|Array of comment objects|A list of comment objects in response to a comment|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
`PUT /api/posts/426/upvote`<br>

Body:<br>
```
{
   "_id": "426",
   "upvote_type": "clap",
   "upvote": true
}
```

Response:<br>
```
{
   "_id": "426",
   "title": "...",
   "body": "....",
   "date_created": "2020-03-12T03:26:09.094Z",
   "upvotes_clap": 2,
   "upvotes_laugh": 10,
   "upvotes_sad": 0,
   "comments": [
    {
      "_id": "1",
      "body": "....",
      "date_created": "2020-03-12T07:54:15.094Z",
      "children": [array of comment objects]
    }
  ]
}
```
Status codes:<br>

`200 OK`: Occurs when specific post has been updated<br>

`400 Bad Request`: Occurs when requested upvote type is invalid<br>

# Comments

## Add Comment
Endpoint: `/api/comments`<br>
Method  : POST<br>
Purpose : Use this API to transmit a new comment to the server.<br>

Send parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|parentID |String|The ID of the comment.|
|body|String|The body of the comment.|

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
POST `/api/comments`<br>

Body:<br>
```
{
  "parentID": "11",
  "body": "Bye world!"
}
```

Response:<br>
```
{
  "message": "..."
}
```
Status codes:<br>

`201 Created`: Occurs when the new comment is successfully created and saved to MongoDB<br>

`400 Bad Request`: Occurs when request is missing information<br>

## Update Comment
Endpoint: `/api/comments/{id}`<br>
Method  : PUT<br>
Purpose : Use this API to edit an existing comment.<br>

Send parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|commentBody|String|The new body text of the selected comment|

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
`PUT /api/comments/4536`<br>

Body:<br>
```
{
   "commentBody": "I'm really hungry"
}
```

Response:<br>
```
{
  "message": "..."
}
```
Status codes:<br>

`200 OK`: Occurs when specific comment has been updated<br>

`400 Bad Request`: Occurs when request is missing information<br>

`404 Not Found`: Occurs when requested comment doesn't exist<br>

## Delete Comment
Endpoint: `/api/comments/{id}`<br>
Method  : DELETE<br>
Purpose : Use this API to delete an existing comment. Comments with no children will be entirely deleted. Comments with children will have comment body deleted so we can retain nested structure<br>

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
`DELETE /api/comments/b742685b`<br>

Response:<br>
```
{
  "message": "..."
}
```
Status codes:<br>

`200 OK`: Occurs when specific comment has been deleted<br>

`404 Not Found`: Occurs when requested comment doesn't exist<br>


