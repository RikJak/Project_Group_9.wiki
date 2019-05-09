The part of the sever handles the video stream service
Standard port **8000**
1. http://SERVER_IP:PORT/video_feed
1. http://SERVER_IP:PORT/settings
1. http://SERVER_IP:PORT/shutdown_stream

### 1. Will show the video feed in the webbrowser. email and api_key has to be send as parameters. This function is locked to the IP that started the server.
**Example:** 130.237.215.167:8000/video_feed\
**Response:** It will send a video stream consisting of jpeg files.
### 3. Send parameters res_x, res_y go get the resolution you want. The Server has to be turned off for this function to work! This function is locked to the IP that started the server.
**Example:** 130.237.215.167:8000/settings?res_x=1920&res_y=1080\
Body: {"res_x":1920,"res_y":1080}\
**Response:** {"msg": "ok", "res": "1920x1080"}
### 3. Will turn the stream off, has to be used if the server is on and the resolution has be be changed.The email and api_key has to be sent.
**Example:** 130.237.215.167:8000/shutdown_stream\
Body: {"api_key"="key", "email"="test@example.com"}\
**Response:** :ok, 200 OR '', 403

