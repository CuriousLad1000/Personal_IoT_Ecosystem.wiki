## Introduction

The Internet of things is an idea of connecting your physical devices
(called things) to the internet to make them smarter and make your life
easier. An IoT ecosystem has devices connected to the internet or the
cloud. These devices collect the data such as temperature, pressure,
heart rate etc. and send it over to the cloud for processing and to gain
meaningful knowledge from it or to convert it into further automated
actions. Realising the huge potential in the technology, there has been
a boom in the organisations providing platforms and services oriented
towards the consumer IoT market.

## 

## Purpose of the implemented system

Considering the amount of revenue involved, each organization wants to
have as many clients as possible. However, the organizations compete
with each other to promote their personalised version of the ecosystem.
The problem arises when the organizations close off their ecosystem and
prevents any external device or service to connect to their ecosystem.

This forces the user to buy all the devices compatible with a particular
ecosystem to get an enriching user experience. Furthermore, it creates a
potential threat of the device becoming useless in case the company is
no longer able to provide the service.

This made us work on making people aware of existing community based
open-source ecosystems and build a prototype that can be implemented on
existing hardware, provide personal data security and eliminates the
threat of vendor locking.

The personalised ecosystem that we created is based around the
community-based IoT platform called *Home Assistant*. This platform can
be installed on our hardware and provides cross-platform compatibility
between thousands of different devices across hundreds of different
brands. This platform is a really good attempt to retake the hold of
data privacy and full control over the IoT infrastructure, since
everything is hosted on our local server, the threat of vendor locking
vanishes.

The Home automation system that we built makes use of Opensource
software and platform to host our ecosystem.

<br/>

<p align="Left">
  <img width = "128" height = "128" src="images/7025d148ee84233607ebd80369ae08f5493d3694.png">
</p>

<br/>
<br/>

The system can easily be hosted on a low power computer such as a
raspberry pi and the connecting nodes can be programmed to communicate
with our server over the MQTT protocol.

The Home Assistant dashboard is highly customisable according to the
user's needs.


<br/>

<p align="Center">
  <img src="images/cd9ca22b734e14377b292a22463abc663f17eaed.png">
</p>

<br/>

<p align="Center"> 
    *figure: a typical Home Assistant dashboard with "things"*  
<a href="https://magazine.odroid.com/article/home-assistant/">(src: Odroid)</a>

</p> 

<br/>

The Home Assistant dashboard contains multiple sensors and actuator
entities which can be controlled through either a mobile app or via a
web browser from any device.

Furthermore, we created an automation script which takes the temperature
readings and turns on an actuator based on the temperature to simulate
the automated HVAC system.

# Prototype Description:

The prototype system implemented uses various kinds of devices working
on different technologies.

On the Node side, we used different kinds of hardware including Arduino
and ESP microcontrollers to create our nodes and send the data from
devices attached to it to the server created on the Raspberry Pi.

## Hardware used:

**Raspberry PI**: The key component to this whole prototype is Raspberry
PI, PI is loaded with a specialized OS which is custom-built for running
an automation platform (*Home* assistant), and all the operations
related to exchange between nodes and the server are handled by it.

Furthermore, the server itself acts as a node and provides a video feed
of the location installed, to demonstrate that it can be used as a
security camera at home.

**PI camera V2**: The camera is used on the Raspberry pi to capture the
video.

**Nodes:**

Two nodes were built on ESP8266 based microcontroller *ESP01s.* This is
a portable controller and provides advanced functionality compared to
Arduino. One is used to fetch the temperature and humidity of the area
it is installed in. Another one acts as an actuator that can control
lights and appliances it is connected.

Another node was built around an Arduino MKR board and is used to
simulate automation functions.

**Temperature and Humidity sensors, LEDs**: These devices act as sensors
and actuators.

**WiFi Router/Gateways (base location and remote location)**: All
devices such as sensors, actuators and server-PI are connected to the
internet through the gateway and are configured for security.

**Languages and firmware platform used**: ESPHome, Arduino C, python,
scripting. These languages are used to configure the sensors and
actuators to the servers and to automate a few operations performed by
the actuators based on the sensor data.

**IoT Platform used**: Home Assistant OS(HASSOS)

This is one of the key products used, the Home Assistant OS is loaded on
Raspberry PI and it provides various features and add-ons which allow
for interoperability and compatibility between various devices and
platforms.

**Communication broker**: Mosquitto broker (MQTT)

**Database server**: Home assistant

**CCTV control**: Motion eye



# 


 <a href="./Communication-pattern">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>