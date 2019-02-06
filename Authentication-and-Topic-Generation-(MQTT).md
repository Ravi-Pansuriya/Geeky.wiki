# Authentication
Authentication is required to authenticate the MQTT client while connecting to the server. This way it helps server to keep only clients connected which are genuine.

To authenticate you need your registered email as username and Auth key as password. (you can find auth key at dashboard of web panel)

If you are using `GeekyMQTT` you just have to simply pass username and password along with WiFiClient while creating class object.
```
// Publisher
MQTTPublisher publisher(client, Username, AuthKey);

// Subscriber
MQTTSubscriber subscriber(client, Username, AuthKey);
```

Or if you are using `PubSubClient`
```
client.connect(clientId, Username, Password));
```
Check [here](https://pubsubclient.knolleary.net/api.html#connect3) for more detail about `connect` method.

Same way you can authenticate your MQTT client if you are using any other client for your development board.

# Topic