# Tank Temperature Sensor
A simple temperature sensor for monitoring the temperature of a water tank. The plan is to make a dumb tank to a smart tank by adding a temperature sensor and a microcontroller to monitor the water temperature and connect it to Home Assistant for remote monitoring and alerts.

## The idea
The idea is to use a Raspberry Pi 3 Model B+ as the microcontroller and a [DS18B20](https://www.electrokit.com/temperatursensor-vattentat-metall-ds18b20) waterproof temperature sensor to measure the water temperature. The Raspberry Pi will read the temperature data from the sensor and send it to Home Assistant for monitoring and alerts. The program will be written in C# and will use the .NET Core framework to run on the Raspberry Pi. The program will read the temperature data from the sensor and send it to Home Assistant using http or MQTT protocol.

## The components
- [Raspberry Pi 3 Model B+](https://www.electrokit.com/raspberry-pi-3-1gb-model-bplus) - A small single-board computer.
- [DS18B20 Temperature Sensor](https://www.electrokit.com/temperatursensor-vattentat-metall-ds18b20) - A waterproof temperature sensor that can be submerged in water.
- [Carbon film resistor 0.25W 4.7kohm (4k7)](https://www.electrokit.com/resistor-4-7k-1-4w-5-pack) - A resistor used for the pull-up configuration of the DS18B20 sensor.
- [Breadboard with jumper wires](https://www.electrokit.com/kopplingsdack-med-kopplingstrad) - A breadboard for prototyping the circuit and jumper wires for connections.
- [Jumper wires](https://www.electrokit.com/kopplingskabel-10st-hane/hona-15cm) - Jumper wires for making connections between components. 
- [Screw terminal block](https://www.electrokit.com/skruvplint-2.54mm-3-polig) - A terminal block for connecting the sensor to the breadboard.
