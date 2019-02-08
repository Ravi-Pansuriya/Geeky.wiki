Geeky has it's own messaging format based on JSON. Every message you publish or receive on subscribe is JSON.

Packet format:
```
{
	"client": "<client_id>",	// String
	"type": "<device_type>",	// Numeric
	"data": {
		// device controlling params...
	}
}
```

Example:
```
{
	"client": "ESP32-1234-PUB",	// Unique client id of device for publishing message
	"type": 1,	// device type
	"data": {
		"power": true	// true -> on, false -> off
	}
}
```

- **client** - is a unique client used to identify which device has published the message and also can be used to prevent unnecessary processing of packet data if device it self is subscribed for same topic.
- **type** - indicates the type of device and make easy to parse data according to specified type.
- **data** - holds the actual values for controlling the device. i.e. power, temperature, modes etc..

For more details about **type** and **data** check [here](https://github.com/Ravi-Pansuriya/Geeky/wiki/Supported-devices-and-sensors)

For parsing and generating JSON packet in Arduino we have used `ArduinoJson`. you can find more details about it [here](https://arduinojson.org).

[**< Prev**](https://github.com/Ravi-Pansuriya/Geeky/wiki/Authentication-and-Topic-Generation-(MQTT)) | [**Next >**](https://github.com/Ravi-Pansuriya/Geeky/wiki/Supported-devices-and-sensors)