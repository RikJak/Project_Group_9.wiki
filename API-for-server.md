Request for the server:
Standard port 5000.
1. http://SERVER_IP:PORT/
1. http://SERVER_IP:PORT/reboot
1. http://SERVER_IP:PORT/photo
1. http://SERVER_IP:PORT/get_MAC
1. http://SERVER_IP:PORT/get_IP
1. http://SERVER_IP:PORT/register

### 1. Will start the video stream server
Example: 130.237.215.167:5000/?api_key=Db-fNOW05Mwe4dcN8AhRdNPRSCtQi8PUInt5Uy3Q&email=mhild@kth.se
### 2.Rebooting the raspberry. This can be used if something is wrong! email and api_key is used for validation
Example: 130.237.215.167:5000/reboot?api_key=Db-fNOW05Mwe4dcN8AhRdNPRSCtQi8PUInt5Uy3Q&email=mhild@kth.se
### 3. Will take a photo 
Example: 130.237.215.167:5000/photo
### 4. Will send the MAC address of the raspberry
Example: 130.237.215.167:5000/get_MAC
### 5. Will send the IP address
Example: 130.237.215.167:5000/get_IP
### 6. Will will put the webserver IP and the local IP on a local file on the device. Will also return the MAC address of the device.
Example: 130.237.215.167:5000/register