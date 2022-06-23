# Interoperability

Interoperability becomes indispensable for Home assistant since the
platform aims to bring different kinds of IoT devices under one roof. It
takes care of it by implementing different kinds of data models for
different devices working on different technologies. Interoperability is
achieved when the following three conditions are met.

## Communication Interoperability

This is also called as the protocol Interoperability. This is achieved
by providing support for different kinds of communication protocol and
protocol converters to make sure different devices can exchange
information with the platform. In our case, all devices make use of the
MQTT protocol that works on TCP/IP.

## Syntactic Interoperability

This is mainly applicable to how the payload is carried by the protocol
used. Talks about the specifics like the header size, endianness,
payload size, checksum etc... Since our project uses MQTT as a standard,
all devices conform to that standard's specifics.

However, there's still a need to make the IoT platform or the device
receiving messages from the broker to understand how to read that
message, and how the message is structured. To do this, the nodes
connected in our system on their first connection send out a message
containing information on how to initialize their device, what topics to
subscribe and how to read that information.

<br/>

<p align="Center">
  <img src="images/6470f104ff29a4eb494e9c737a2159cd8ecc86f4.png">
</p>

<br/>

<p align="Center"><i> topic to which HA subscribes to discover new devices </i></p>



Home assistant in general keeps an eye on topics that fall under
"**homeassistant/**" topic. Any device or sensor that wants to connect
to this platform (*for MQTT*) will have to publish its configurations to
this topic in a specific format that is understandable by the HA.


<br/>

<p align="Center">
  <img src="images/502f87536337c12efc162e74d389848e17ef92d0.png">
</p>

<br/>
<br/>

Home assistant accepts the config in JSON format and from this message
we can see that our temperature sensor node is broadcasting all the
important information related to it to this channel. Including its name,
topic to check its status, multiple topics for temperature and humidity
readings, and their unit of measure as well!

## Semantic Interoperability

This is what assigns meaning to the data. Without semantic
interoperability, the platform will have no idea what data means and how
to deal with the data. As observed in the previous case, this is
achieved by the sensor node broadcasting its information including the
unit of measure for the readings being sent and the kind of information
that is being published to the topic.


<br/>

<p align="Center">
  <img src="images/5a5e3a388eaf8e957c1aec30a5277b810d77cbde.png">
</p>

<br/>

<p align="Center"> <i> semantic Interoperability achieved by the temperature node. (HA
platform) </i></p>



# 

 <a href="./Communication-pattern">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 

 <a href="./IoT-Nodes">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>