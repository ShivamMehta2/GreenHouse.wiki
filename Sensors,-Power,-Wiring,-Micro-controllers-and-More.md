# Sensors, Wiring, Micro-controllers and Power
All the Sensors and Micro controllers are held onto plastic board. Each sensors are screwed onto the board using nylon screws and standoffs. All sensors are controlled with the Arduino
## Sensors
They are about 5 sensors used in this project. All work with each other.

**DHT 11 Sensor:** This is a temperature and humidity sensor mostly used for the data collection. It has three pin outs, ground, power and signal. Signal goes to any of the Arduino digital pins. The sensor requires the dht.h library and can be easily coded. All that is needed, is for you to call dht.temperature or dht.humidity to receive the information. In this project, it will be mounted inside the frame for collecting data.

**Soil Moisture Sensor:** This sensor comes in two parts, the prongs and the mini circuit piece. You stick the prongs in the soil and attach it with jumper cables to the mini circuit piece. The circuit piece will use the prongs to calculate the moisture level in hte soil and send the analog or digital data to the Arduino. This is great for data collection and determine when we want to water the plant/soil. In the Arduino code, you will need to convert the analog data into a percent. You can find this by getting very dry soil and marking the lowest analog value. Then do that with very wet solid to find max analog vale. Use these two values to convert to a percentile.

**DS3231 Time and Temp Sensor:** This sensor is used to find the local time or date set by the user and temperature. It will be used to time the lighting for the plants. This may seem unneeded as we can just use the timer on the Arduino. We use this as the time on Arduino will be adjusted over time and not accurate especially if we are timing for long periods(8-12hrs). You will need a library for this(found on code page). Load one of the basic examples included, and un-comment the section were you upload the current time and date. Code in the current time and date and upload that code. After that you can simply access the date and time. It has 2 signal, power and ground pinouts.

**2 Relay Module:** This is module used for turning on/off the water pump and the lighting. The relay can take high voltage and turn them on or off, depending the information received by the Arduino. They are two options, closed state or open state. Closed state will by default connect the circuit and vic-versa for the open state. It has 2 signal, power and ground pin outs. The signal is for the respective relay.

**16x2 LCD:** This is a basic 16x2 digital LCD with a I2C module. the module will help prevent having 10+ cables to the Arduino to just 2 cables. It is used to display the other sensor data such as temp, humidity and time. It refreshes every 40 seconds and coded through the Arduino. It requires a the newLiquidCrystal Library and can be used just like printing to the serial output.

## Power

They are 4 main things that need to be powered, the Arduino and sensors, the lighting, water pump and Raspberry pi. The pump connects straight to the wall, so all that needed is taking on of the power leads and connecting it to the relay. The lighting for my situation, requires a power adapter that was included in the lighting kit. The lighting also needs to connect to the relay so that was done as well. Furthermore, the Raspberry Pi 3 has its own power adapter that will supply it power. Lastly, the Sensors are all connected to the 5v on the Ardiuno board. The Arduino itself, is powered by a DC power supply which goes through a DC buck converter.

## Wiring 

All the sensors are connected with jumper cables and are routed behind the plastic board. This is great for organization and for maintenance, if anything were to fail in the future.

## Micro controllers 
The code is available on [here](https://github.com/ShivamMehta2/GreenHouse/tree/master/Main). This is more of the dummy, and is only used to collect data, water the plants, and time the lighting. All the necessary data goes to the Pi 3 for graphing and Data collection. Both are also mounted on the plastic board.