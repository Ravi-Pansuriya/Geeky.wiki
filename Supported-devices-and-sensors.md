### Supported Devices:
| Devices                 | Type  | Geeky       | Amazon Alexa | Google Home |
|-------------------------|-------|-------------|--------------|-------------|
| **Switch**              | 1     | Yes         | Yes          | Yes         |
| **Outlet**              | 2     | Yes         | Yes          | Yes         |
| **Light**               | 3     | Yes         | Yes          | Yes         |
| **Color Light (RGB)**   | 4     | Yes         | Yes          | Yes         |
| **Air Conditioner**     | 5     | Yes         | No           | Yes         |
| **Thermostat**          | 6     | No          | No           | No          |
| **Fan**                 | 7     | Yes         | Yes          | Yes         |
| **Ceiling Fan**         | 8     | Yes         | Yes          | Yes         |

### Supported Sensors:
| Sensors               | Type | Geeky       | Amazon Alexa | Google Home |
|-----------------------|------|-------------|--------------|-------------|
| **Temperature**       | 101  | Yes         | No           | No          |
| **Humidity**          | 102  | Yes         | No           | No          |
| **Ambient Light**     | 103  | Yes         | No           | No          |

Sensors data can only be updated via publishing packet using MQTT client. And only readable via Geeky web panel and mobile app as of now. (Feature to read sensor values by Alexa and Google Home will be added later)

## MQTT message format:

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

For parsing and generating JSON packet in Arduino we have used `ArduinoJson`. you can find more details about it [here](https://arduinojson.org).

### Data Packet Formats:
**1. Switch**


[**< Prev**](https://github.com/Ravi-Pansuriya/Geeky/wiki/Authentication-and-Topic-Generation-(MQTT)) | [**Next >**](https://github.com/Ravi-Pansuriya/Geeky/wiki/Linking-with-Amazon-Alexa)