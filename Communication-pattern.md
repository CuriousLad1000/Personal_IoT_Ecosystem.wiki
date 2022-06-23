## Communication pattern:

The prototype majorly follows the Device to Gateway pattern. In this
pattern, the device talks to another device or cloud service via a
gateway (WIFI routers) in a local/remote network. In the context of our
project, the nodes installed at one location connect to the Internet via
a gateway at that location and then information is sent to the server at
the respective IP address. The server at the base location is also
connected to the internet via a gateway.

<br/>

<p align="Center">
  <img src="images/c4d12bff61ff5134306119d85decb656c552e0f7.png">
</p>

<br/>
<br/>

## 

## Communication Paradigm:

The Home assistant IoT platform provides very high flexibility in terms
of what is connected to it and what communication paradigm it follows.
For our use case, our devices connected to the system follow the
**Publish-Subscribe Pattern**. Due to the nature of our system, we
require a pattern that works asynchronously. In our system, the nodes
act as publishers and our server acts as the broker in between and the
IoT platform used to visualize that data acts as the subscriber.

## Protocol:

The communication in our projects is entirely dependent on the MQTT
protocol.

MQTT is a lightweight message transport protocol which was designed to
be simple and easy to implement. This runs directly over TCP/IP and can
be used in constrained environments such as the Internet of Things
(IoT).


<br/>

<p align="Center">
  <img src="images/c03cebe5d507dcc0ea266f7d7c3b3511744f85ed.png">
</p>

<br/>
<br/>

In our project, we are using "Mosquitto" as the broker which is an
open-source MQTT broker. All the components connected to the MQTT namely
publishers, subscribers or both are referred to as "clients". It uses
subject/based filtering of messages i.e.; every message contains a
subject that the broker can use to determine whether the client gets the
message or not. A broker is like a message exchange server that receives
the messages from publishers and routes the messages to subscribers to
that particular topic.


<br/>

<p align="Center">
  <img src="images/7e8db4ca9f0a3207048d0b901e692144af38abe8.png">
</p>

<br/>
<br/>

*various topics listed under different devices providing different
information.*

### Connection establishment in MQTT:

The Clients need to know the IP address and port number of the MQTT
Broker beforehand. The client sends a CONNECT message to the broker. The
broker responds with a CONNACK message. Each MQTT client is identified
by an identifier called ClientId. Username and password for client
authentication and authorization can also be sent to the Broker.

### MQTT publish and subscribe:

An MQTT client can publish messages as soon as it connects to a broker
using a PUBLISH message. Each message must contain a topic that the
broker can use to forward the message to interested clients. Messages
are published using a topic name. Topic names are simple strings
hierarchically structured with forward slashes as delimiters. Each
PUBLISH message also has a packet identifier, which allows clients and
brokers to retransmit and detect duplicates.


<br/>

<p align="Center">
  <img src="images/09479a474812103249a0712ce0ecb926285e505d.png">
</p>

<br/>
<br/>

To receive messages on topics of interest, the client sends a SUBSCRIBE
message to the MQTT broker. Each message contains a Packet Identifier
and a list of Subscriptions (Topics) the client is interested in. Broker
confirms each SUBSCRIBE message with a SUBACK message. UNSUBSCRIBE
message is similar to the SUBSCRIBE message and has a packet identifier
and a list of topics. UNSUBACK is sent from the Broker to the client.


<br/>

<p align="Center">
  <img src="images/f73daf511e4cce5b7985c1fb0468795c935b48bb.png">
</p>

<br/>
<br/>



# 

 <a href="./Introduction">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 

 <a href="./Interoperability">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>