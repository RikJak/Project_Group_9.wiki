Request for the server:
Standard port **5000**.
1. http://SERVER_IP:PORT/
1. http://SERVER_IP:PORT/reboot
1. http://SERVER_IP:PORT/get_MAC
1. http://SERVER_IP:PORT/get_IP
1. http://SERVER_IP:PORT/register
1. http://SERVER_IP:PORT/start_sensor

### 1. Will start the video stream server
**Example:** 130.237.215.167:5000/?api_key=Db-fNOW05Mwe4dcN8AhRdNPRSCtQi8PUInt5Uy3Q&email=mhild@kth.se\
**Response:** {"port": 8000, "server_ip": "130.237.215.167"}
### 2.Rebooting the raspberry. This can be used if something is wrong! email and api_key is used for validation. There will not be a response because the raspberry will reboot
**Example:** 130.237.215.167:5000/reboot?api_key=Db-fNOW05Mwe4dcN8AhRdNPRSCtQi8PUInt5Uy3Q&email=mhild@kth.se\
**Response:** There was an error connecting
### 3. Will send the MAC address of the raspberry
**Example:** 130.237.215.167:5000/get_MAC\
**Response:** {"MAC_address": "0xb827eb35ffde"}
### 4. Will send the IP address
**Example:** 130.237.215.167:5000/get_IP\
**Response:** {"IP_address": "130.237.215.167"}
### 5. Will will put the webserver IP and the local IP on a local file on the device. Will also return the MAC address of the device.
**Example:** 130.237.215.167:5000/register\
**Response:** {"MAC_address": "0xb827eb35ffde"}
### 6. Command to start the sensor server! Validation is needed to start the sensor server
**Example:** 130.237.215.167:5000/start_sensor?api_key=Db-fNOW05Mwe4dcN8AhRdNPRSCtQi8PUInt5Uy3Q&email=mhild@kth.se\
**Response:** {"port": 6000, "server_ip": "130.237.215.167"}

## Private API, this is used for communication from other severs on the raspberry and can only be reached from the raspberry
7. http://SERVER_IP:PORT/photo
### Will take a photo and save it on the raspberry
8. http://SERVER_IP:PORT/motion_photo
### Will take a photo and save it on the raspberry. It will also send the picture to the webserver.