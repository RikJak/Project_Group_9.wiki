# This part will show the API documentation of the sensor server. The server is started from the main server!
The standard port is **6000**
1. http://SERVER_IP:PORT/sensor_on
1. http://SERVER_IP:PORT/sensor_off
### 1. This function will turn on the sensor. It will respond with a json message "Sensor turned on" or a fail message if the video stream is running, "Sensor could not start because video stream is running".
**Example:** 130.237.215.167:6000/sensor_on\
**Response:** {"msg": "Sensor turned on"} or {"msg": "Sensor could not start because video stream is running"} 
### 2. This function will turn off the sensor. It will respond with a json message "Sensor turned off" if its successful. 
**Example:** 130.237.215.167:6000/sensor_off\
**Response:** {"msg": "Sensor turned off"}