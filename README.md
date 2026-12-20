# MQTT (APP-BASED LED ON/OFF CONTROL USING ESP32)

## AIM
To control an LED connected to an ESP32 board remotely using a mobile application through the MQTT communication protocol.

## COMPONENTS REQUIRED

### HARDWARE:
- ESP32 Development Board
- LED
- 220Ω Resistor
- Breadboard
- Jumper Wires
- USB Cable
- Android Smartphone

### SOFTWARE:
- Arduino IDE
- MQTT Mobile Application
- MQTT Broker (HiveMQ Public Broker)
- PubSubClient Library
- Wi-Fi Connection

## PIN CONNECTIONS

| LED Pin | ESP32 |
|---|---|
| Anode (+) | GPIO 2 (through 220Ω resistor) |
| Cathode (-) | GND |

## WORKING PRINCIPLE

MQTT (Message Queuing Telemetry Transport) is a lightweight messaging protocol used for communication between IoT devices.

In this project, the ESP32 connects to a Wi-Fi network and an MQTT broker. The mobile application publishes ON or OFF messages to a specific MQTT topic. The ESP32 subscribes to that topic and receives the messages to control the LED.

- ON: LED turns ON.
- OFF: LED turns OFF.

## PROGRAM

    #include <WiFi.h>
    #include <PubSubClient.h>

    // Wi-Fi Credentials
    const char* ssid = "YOUR_WIFI_NAME";
    const char* password = "YOUR_WIFI_PASSWORD";

    // MQTT Broker
    const char* mqtt_server = "broker.hivemq.com";

    const char* topic = "haritha/esp32/led";

    const int ledPin = 2;

    WiFiClient espClient;
    PubSubClient client(espClient);

    // MQTT Callback Function
    void callback(char* topic, byte* message, unsigned int length) {

      String receivedMessage = "";

      for (int i = 0; i < length; i++) {
        receivedMessage += (char)message[i];
      }

      Serial.print("Received Message: ");
      Serial.println(receivedMessage);

      if (receivedMessage == "ON") {
        digitalWrite(ledPin, HIGH);
        Serial.println("LED ON");
      }

      else if (receivedMessage == "OFF") {
        digitalWrite(ledPin, LOW);
        Serial.println("LED OFF");
      }
    }

    // Connect to MQTT Broker
    void reconnect() {

      while (!client.connected()) {

        Serial.print("Connecting to MQTT...");

        if (client.connect("ESP32_LED_Client")) {

          Serial.println("Connected");

          client.subscribe(topic);

        }

        else {

          Serial.print("Failed, rc=");
          Serial.println(client.state());

          delay(2000);
        }
      }
    }

    void setup() {

      Serial.begin(115200);

      pinMode(ledPin, OUTPUT);
      digitalWrite(ledPin, LOW);

      // Connect to Wi-Fi
      WiFi.begin(ssid, password);

      Serial.print("Connecting to Wi-Fi");

      while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
      }

      Serial.println("\nWi-Fi Connected");

      // Configure MQTT
      client.setServer(mqtt_server, 1883);
      client.setCallback(callback);
    }

    void loop() {

      if (!client.connected()) {
        reconnect();
      }

      client.loop();
    }

## PROCEDURE

1. Connect the LED to GPIO 2 of the ESP32 through a 220Ω resistor.
2. Connect the ESP32 board to the computer using a USB cable.
3. Open Arduino IDE and install the Wi-Fi and PubSubClient libraries.
4. Enter the Wi-Fi SSID and password in the program.
5. Configure the MQTT broker and topic.
6. Upload the program to the ESP32 board.
7. Open the MQTT mobile application.
8. Connect the mobile application to the same MQTT broker.
9. Publish messages using the configured MQTT topic.
10. Send ON and OFF messages from the mobile application.
11. Observe the LED switching ON and OFF according to the received messages.
## OUTPUT
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/6275fc97-e8cc-4bd8-8c7c-af1e18d12136" />

## RESULT

### MQTT-Based Mobile Application LED Control Using ESP32

The LED was successfully controlled remotely using a mobile application through MQTT communication.

- ON: The LED glows when the ESP32 receives the ON message.
- OFF: The LED turns OFF when the ESP32 receives the OFF message.

Thus, an MQTT-based IoT system was successfully implemented to control an LED remotely using an ESP32 and a mobile application.
