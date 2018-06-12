# Sensors, Wiring, Micro-controllers and Power
All the Sensors and Micro controllers are held onto plastic board. Each sensors are screwed onto the board using nylon screws and standoffs.
## Sensors
They are about 6 sensors used in this project. All work with each other.

**DHT 11 Sensor:** This is a temperature and humidity sensor mostly used for the data collection. It has three pin outs, ground, power and signal. Signal goes to any of the Arduino digital pins. The sensor requires the dht.h library and can be easily coded. All that is needed, is for you to call dht.temperature or dht.humidity to receive the information. In this project, it will be mounted inside the frame for collecting data.

**Soil Moisture Sensor:** 