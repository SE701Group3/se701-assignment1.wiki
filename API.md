API will go here<br>

# /api/post<br>
Method : POST<br>
Purpose: Use this API to transmit a new post to the server.<br>
Send parameters<br>

|Parameter Name|Format|Purpose|
|---|---|---|
|message|String|The message to be transmitted. Utf-8 string.<br> Cannot exceed 256 bytes in length.<br>Message is not encrypted.|
|sender_created_at|String of Float unix time|The local time of the user when this message was created|

Return parameters:
|Parameter Name|Format|Purpose|
|---|---|---|
|response|String|Says ‘ok’ if request ok, or ‘error’ if not|
|message (optional)|String|Contains error message (if applicable)|

_Example:_<br>
POST /api/post<br>
Body:<br>
{<br>
  "message": "Hello world!",<br>
  "sender_created_at" : "1556931977.0179243",<br>
}

Response:<br>
{<br>
  "response": "ok"<br>
}