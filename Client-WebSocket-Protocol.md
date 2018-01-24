# General rules
* All client requests need to contain a requestId (random UUID) and are acknowledged with an AckMessage or an ErrorMessage referencing the requestId.
* Server side events don't require acknowledgements

# Establishing connection
* Call the websocket URL and add an accessToken as a GET-parameter (i.e. http://localhost/websocket?access_token=xxx)
* If the login is valid, the server will respond with a HelloMessage, that contains your character id (nullable) and the battle your character is currently participating (nullable). Additional information needs to be obtained using the REST API.
