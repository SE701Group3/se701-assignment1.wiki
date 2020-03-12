API will go here<br>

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
|post.date_created|String of Float unix time|The local time of the user when this post was created|
|response|String|Says ‘ok’ if request ok, or ‘error’ if not
|message (optional)|String|Contains error message (if applicable)|

_Example_:<br>
GET /api/post

Response:<br>
{<br>
   "posts": [<br>
    {<br>
      "id": 426<br>
      "title": "...",<br>
      "body": "....",<br>
      "date_created": "1556930832.311930"<br>
    }<br>
  ],<br>
  "response": "ok"<br>
}



# /api/post/create<br>
Method : POST<br>
Purpose: Use this API to transmit a new post to the server.<br>
Send parameters<br>

|Parameter Name|Format|Purpose|
|---|---|---|
|title|String|The title of the post|
|body|String|The body of the post.|
|sender_created_at|String of Float unix time|The local time of the user when this post was created|

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|response|String|Says ‘ok’ if request ok, or ‘error’ if not|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
POST /api/post/create<br>
Body:<br>
{<br>
  "title": "First post"<br>
  "body": "Hello world!",<br>
  "sender_created_at" : "1556931977.0179243",<br>
}

Response:<br>
{<br>
  "response": "ok"<br>
}

# /api/post/{id}<br>
Method : GET<br>
Purpose: Use this API to fetch a single post in detail, including it's comments.<br>
Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|id|Integer|The selected post's ID|
|title|String|The title of the selected post|
|body|String|The body of the selected post|
|date_created|String of Float unix time|The local time of the user when the post is created|
|comments|array of next|A list of comments with the following fields:|
|comments.id|Integer|The comment ID|
|comments.body|String|The body of the comment|
|comments.date_created|String of Float unix time|The local time of the user when the comment is created|
|response|String|Says ‘ok’ if request ok, or ‘error’ if not|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
GET /api/post/{id}<br>

Response:<br>
{<br>
   "id": 426<br>
   "title": "...",<br>
   "body": "....",<br>
   "date_created": "1556930832.311930"<br>
   "comments": [<br>
    {<br>
      "id": 1<br>
      "body": "....",<br>
      "date_created": "1556930976.311930"<br>
    }<br>
  ],<br>
  "response": "ok"<br>
}

# /api/post/{id}/comment<br>
Method : POST<br>
Purpose: Use this API to transmit a new comment to the server.<br>
Send parameters<br>

|Parameter Name|Format|Purpose|
|---|---|---|
|id|Integer|The ID of the post|
|body|String|The body of the comment.|
|sender_created_at|String of Float unix time|The local time of the user when this comment was created|

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|response|String|Says ‘ok’ if request ok, or ‘error’ if not|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
POST /api/post/{id}/comment<br>
Body:<br>
{<br>
  "id": 426<br>
  "body": "Bye world!",<br>
  "sender_created_at" : "1556954389.0179243",<br>
}

Response:<br>
{<br>
  "response": "ok"<br>
}