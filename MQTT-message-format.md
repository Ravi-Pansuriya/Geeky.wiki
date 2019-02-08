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

For parsing and generating JSON packet in Arduino we have used `ArduinoJson`. you can find more details about it [here](https://arduinojson.org).