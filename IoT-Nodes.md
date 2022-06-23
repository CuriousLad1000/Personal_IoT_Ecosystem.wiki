# IoT Nodes preparation

## ESP Home

ESPHome is a system that is installed in the form of firmware on the
devices based on ESP8266/ESP32 microcontrollers to enable IoT
functionality. The environment provides a simple yet powerful
configuration programming to remotely control the various peripherals
attached to it through the Home Automation systems.

<br/>

<p align="Center">
  <img src="images/5424c4df8062bd377d76082740ef2ad1b870bb1a.png">
</p>

<br/>
<br/>

The Environment supports huge amounts of sensors and actuators and also
provides ways to control our custom sensors and actuators via various
protocols including ESP native API, MQTT, Bluetooth, UART, CAN etc...


<br/>

<p align="Center">
  <img src="images/5e07f4a8cfc944b5b3751945cf306cef598dff67.png">
</p>

<br/>
<br/>

In this project, we are going to use ESP home as our driver for a few
nodes to successfully communicate with our server hosted on the
Raspberry Pi server over MQTT.

Additionally, the Home assistant will be used to provide the frontend
support to these devices where it will publish commands to these devices
and subscribe to the messages coming from these nodes. The MQTT message
broker is also locally hosted on Raspberry pi and is configured to be
publicly accessible over the internet.

### Challenges:

Despite being easy to install and manage, the ESP Home nodes still
require programming and configurations to some extent. Depending on the
nodes and devices attached to the controller, and communication protocol
used, the configuration needs to be prepared for each node individually.


<br/>

<p align="Center">
  <img src="images/4cf461938b2fc99e496856093dd7e6754ce2f92c.png">
</p>

<br/>

<p align="Center"><i> sample configuration snippet for connecting to the MQTT server. </i></p>

There is extensive support available for preparing the configurations
and steps to flash it on the nodes on ESP Home's official website and
through community forums.

Other than the firmware installation, the nodes also need to be
physically prepared.

Depending on the location where it is installed and the power source
used to power it up, the nodes might require an enclosure and some
physical connections to the devices, batteries, voltage regulators
etc...

ESP8266 based modules are usually barebone when compared to Arduino
based modules which are more plug-and-play friendly and so, some level
of technical expertise is required while working with these controllers.
Also, unlike regular Arduino devices that usually work on 5v logic,
these tiny controllers are highly voltage-sensitive and work on 3.3v
logic only. Giving anything more than 3.3v will burn the nodes rendering
them useless.


<br/>

<p align="Center">
  <img src="images/65a121e3c400c0fba5afacb575969f2e960fd92e.jpg">
</p>

<br/>
<br/>
<br/>

<p align="Center">
  <img src="images/fa5f9e5eb1fe7766ce68a189b06bd82a855cff13.png">
</p>

<br/>

<p align="Center"><i> A generic ESP 01s board and its pinout </i></p>

Despite these drawbacks, these controllers offer a wide variety of
advantages including\...

-   Extremely small form factor,

-   Onboard Wi-Fi (no external Wi-Fi module required)

-   Offers Deep Sleep functionality to turn off peripherals to save
    battery.

-   Works on existing internet infrastructure (2.4Ghz n-band) and
    doesn't require any specialised gateway like the ones necessary for
    Zigbee devices, making them more home-friendly.

-   Cheaper compared to other microcontrollers and offers the same or
    better performance.

-   Highly adaptable. Can change the firmware to something other than
    ESP Home, eg: using the same one as used on Arduinos.

-   OTA programmable. ESP Home offers one major advantage all its nodes
    are OTA programmable, meaning, once the node is programmed, it can
    be programmed remotely without ever physically connecting the node
    to a PC.

## ESP Home Interface


<br/>

<p align="Center">
  <img src="images/34c88d23e2c368f132690d996ae1a6d275713763.png">
</p>

<br/>
<br/>

The User interface provides an easy way to add a new device and program
it.\
here I have created a few sensors nodes DHT-1 and DHT-2, that publish
the temperature and Humidity to the MQTT server.

The files are stored as "*. YAML*" and can be compiled and uploaded from
the interface itself.

## Programming the Node:


<br/>

<p align="Center">
  <img src="images/af964b0880ae0131b146de9fe6d2589176404f82.png">
</p>

<br/>
<br/>

**name** tag under esphome is used to identify your node on ESPHome.

**board** tag defines the type of microcontroller used.

**logger**: is an optional tag used to enable data logging on the node
itself.

**api**: Used to enable access to ESPHome protocol for the Home
assistant.

**mqtt**: Tag is used to enable access via MQTT in which we need to
define sub-parameters.

**broker**: address of the MQTT server.

**port**: port of mqtt server.

**username**: username to connect to the server.

**password**: pass for connection to the server.

**client_id**: defines how this node will be identified to the server.

**discovery**: whether to make this node discoverable to nearby services
or not.

**ota**: configs related to ota access including password etc...

Other than these tags, there are multiple tags used to configure the
nodes as required.


<br/>

<p align="Center">
  <img src="images/d325f952e461ed37e6211aceaa8957ae7329e6bc.png">
</p>

<br/>
<br/>

**wifi**: tag used to provide wifi access credentials under it.

**ap**: tag is used to provide a fallback hotspot mode where the node
starts broadcasting a wifi network to which user can connect to and
reconfigure parameters through the captive portal hosted by the node in
case original wifi access is unavailable.

**sensor**: tag is used to define the type of sensors connected to the
node, its configuration, parameters that the sensor will broadcast and
its time interval. Here, DHT22 sensor is defined and will broadcast its
temperature and humidity readings every 60s.


<br/>

<p align="Center">
  <img src="images/431a10f718aae9a8bdeac8edeb9fb215e074d111.png">
</p>

<br/>
<br/>

Similarly, Relay control can be configured under the **switch** tag
where we can define the pin it is connected to and the default
functionality of whether the device will be active high or active low
when the switch state is toggled. Also, we can define the default state
in case of power loss, whether to switch to the previous state, turn off
or to turn it on when the power restores.

After the configuration is created, the compiler compiles and either
directly flash to the node or generated a .bin file to be flashed by the
user manually.


<br/>

<p align="Center">
  <img src="images/257411ea372300bb28aeeee7c65a15314b8a7874.png">
</p>

<br/>
<br/>

The user can then use the flasher utility provided by the ESP Home to
flash these firmware files to the nodes. Once done, power cycle the
device and it will automatically connect to the configured wifi and
connect to the server.


<br/>

<p align="Center">
  <img src="images/6e48ae57147551061be5ef2fb90caeddcb49d7f4.jpg">
</p>

<br/>

<p align="Center"><i> ESP-01s Node being programmed for DHT-22 sensor </i></p>

<br/>

<p align="Center">
  <img src="images/914eabd92b4103b277a67e7f11df39e5015647d1.jpg">
</p>

<br/>
<br/>

<br/>

<p align="Center">
  <img src="images/97a2a608284fc8795c3dd5d1f7c6dddebb2cb54d.jpg">
</p>

<br/>

<p align="Center"><i> IoT Temperature Nodes </i></p>

# 

 <a href="./Interoperability">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 

 <a href="./Bootstrapping-and-Onboarding">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>