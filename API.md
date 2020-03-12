API will go here<br>

# /api/post<br>
Method: GET<br>
Purpose: Use this API to load all posts stored on the server.<br>

Return Parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|response|String|Says ‘ok’ if request ok, or ‘error’ if not
|message (optional)|String|Contains error message (if applicable)|
|posts|(array of next)|A list of posts with the following fields:|
|post.id|Int|The post id|
|post.title|String|The post title|
|post.body|String|The post body|
|post.date_created|String of Float unix time|The local time of the user when this post was created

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
|body|String|The body of the post. Utf-8 string.<br> Cannot exceed 256 bytes in length.<br>Body is not encrypted.|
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