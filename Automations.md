# Implementing Automations using Home Assistant

1.  Declaring component entity in Home Assistant

<br/>

<p align="Center">
  <img src="images/f422f6e2e02b93e8522eb4742675f4b5ab1632eb.png">
</p>

<br/>
<br/>

To initiate an entity for home assistant, first the type of entity is
declared (light, sensor, etc), after that, platform, name and properties
of the entity are needed based on type and purpose of the object
represented by the entity. After the entity is declared, home assistant
server needs to be reset for the entity to be updated

For entity for object that has input/output sent over MQTT broker, the
topic needs to be specified as well. For output from the control server,
payload for off and on states need to be dictated.

2.  Programming home automation in Home Assistant

There are 2 main ways to program in home assistant:

-   Create a script then create automation task to use said script, this
    way the entities are controlled in more flexible way


<br/>

<p align="Center">
  <img src="images/a37ca64d3b2c1e6ad2437ca09ebeaedb073445c0.png">
</p>

<br/>
<br/>

Create automation task controlling entities directly, this way reduces
the work needed to program automation tasks, but less flexible


<br/>

<p align="Center">
  <img src="images/378ae343581aaab2b98bbffa120be010b4f9cbeb.png">
</p>

<br/>


<br/>

<p align="Center">
  <img src="images/c50c84a250846a23804568a149c883ebfe5f4b06.png">
</p>

<br/>


<br/>

<p align="Center">
  <img src="images/034deef2b47b3b3d69f91ff81eb709bc0f2fc16c.png">
</p>

<br/>
<br/>



# 

 <a href="./Bootstrapping-and-Onboarding">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 

 <a href="./Challenges">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>