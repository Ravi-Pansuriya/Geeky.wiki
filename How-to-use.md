1. Goto [https://iot.geekyworks.com](https://iot.geekyworks.com) and signup for an account.
2. Login and create a controller with proper name (Controller holds a group of different types of devices. It's like a Hub)
3. Click on newly created controller and add new devices. (Select device type to add different types of devices/sensors)
4. Copy `auth key` displayed on dashboard (Auth key is required to authenticate device connected via MQTT client)
5. Copy controller id which is useful to subscribe a topic and received messages only published by devices/sensors under that controller.
6. Also copy device ids which are used to identify device/sensor while communicating with server and also used to subscribe and listen to specific device/sensor messages.
7. Check examples for connections and basic communication using Esp32 [here](https://github.com/Ravi-Pansuriya/Geeky/tree/master/Esp32/Example-01).

[**< Prev**](https://github.com/Ravi-Pansuriya/Geeky/wiki) | [**Next >**](https://github.com/Ravi-Pansuriya/Geeky/wiki/Authentication-and-Topic-Generation-(MQTT))