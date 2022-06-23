## Challenges faced during the prototyping.

### Preparing the Temperature Nodes

From Nodes\' perspective, we decided to go with something unknown to us
and yet quite appealing. We used a new kind of microcontroller to build
our nodes instead of an Arduino which were more familiar with and was
relatively easier to implement.

The temperature node was built on a microcontroller board called ESP01
which uses ESP8266 as the SOC. Unlike Arduino, this board was tiny in
size and most importantly had an onboard Wi-Fi which would fulfil our
condition of using existing infrastructure at home (our wifi router) to
connect to the cloud.

However, there were hardware and software challenges that we faced while
implementing node on this controller.

First, unlike Arduino which works on 5v logic and operates on a wider
range of power, this board works on 3.3v logic and is highly sensitive
to input voltages. This means we somehow needed to regulate our 5v
supply to provide 3.3v to power this board.

Furthermore, while implementing firmware, we realised that in order to
implement the deep sleep feature to save power, we had to physically
hack the hardware to short some pins barely visible by the naked eye.
That required some real practice to get it right in a few tries.

## Preparing the security camera node

One of the major problems we faced was with the integration of the PI
camera with Home Assistant OS. Most of the home assistant products have
compatibility with PI camera but Home Assistant OS was not compatible
directly with it. So, we had to find a reliable solution for this issue.

For the camera to work, an alternate video driver needs to be loaded
when the Raspberry Pi boots. On Raspberry Pi OS (and many others), the
alternate driver is included with the OS installation image, and
switching to the alternate driver requires some manual configurations
before it starts working. Following the steps provided in the link and
enabling the camera through manipulating the config.txt present in the
boot directory allowed us to integrate the PI camera with Home Assistant
OS.

Link:
<https://gist.github.com/enegaard/a57af286205914bd912270c89650fb1b>

We faced challenges at various stages while preparing the node,
assembling the hardware, designing the casing for it etc...

### Final words: *From prototype to the real product!*

Considering that this project was built as a proof of concept, to
implement it in a real-world situation, we would require to make a few
adjustments to the node's hardware as well as the firmware to extend
battery life without compromising its functionality.

Also, since we are in full control of not only the nodes but the server
as well as hosting of the IoT platform, we would require to reinforce
our home network security as accessing these devices from outside would
potentially expose them to the internet and would increase possibilities
of hacks and DDOS attacks. One solution would be to isolate our local
network and only access it via an end-to-end tunnelled VPN or a reverse
proxy from outside. Due to lack of time and the complex nature of tasks,
we were unable to implement it right now as it would also require
recreating and reconfiguring the entire ecosystem to improve security.


# 

 <a href="./Automations">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 