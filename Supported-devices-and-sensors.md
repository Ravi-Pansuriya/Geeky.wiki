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

### Data Packet Formats:
**1. Switch**


[**< Prev**](https://github.com/Ravi-Pansuriya/Geeky/wiki/Authentication-and-Topic-Generation-(MQTT)) | [**Next >**](https://github.com/Ravi-Pansuriya/Geeky/wiki/MQTT-message-format)