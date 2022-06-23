# Bootstrapping and Onboarding

Setting up the entire project to make it functional. Bootstrapping is
the process by which the IoT device initiates its life in a security
domain and includes authenticated parameters to connect to the network.

Earlier we have already seen how to configure the nodes and provide them
with correct authentication parameters to make them connectable to the
internet.

## Installing Home Assistant Operating System on Raspberry PI

The following hardware devices are required to install the Home
Assistant OS on Raspberry PI: Raspberry Pi3B, SD card, Ethernet cable
while the connecting device, SD card reader, power supply.

Software required to run this process:

Raspberry Pi4 image - 64 bit for 8GB model.

Etcher-- Open-source software to write Home Assistant image to SD card.

### Step to install:

-   Run Etcher installer.

-   Plugin Home Assistant (SD card) which has faster reading and writing
    speed.

-   Choose "Flash from URL".

-    Select and copy the URL required for Raspberry Pi.

-   Now paste the URL in Balena Etcher and click okay.

-   Balena Etcher downloads a home Assistant image.

-   Click "Select target" when the download is completed.

-   Select the SD card from the screen that is plugged into the machine.

-   Click on the "Flash" option to proceed further.

-   Etcher will confirm once the image writing is completed.

### Start Raspberry Pi:

-   Take SD card and insert into Raspberry Pi.

-   Connect Pi with Ethernet cable for network.

-   Attach power cable and LED light starts flashing.

-   After few minutes a new version of Home Assistant on
    homeassistant.local:8123 appears on desktop.

-   If unable to access Home Assitant at homeassistant.local:8123, we
    can try it at [[http://X.X.X.X:8123]{.ul}](http://x.x.x.x:8123)
    (where X.X.X.X is replaced with Raspberry Pi's IP address). 

## Configuring the Home Assistant:

-   Once the Home Assistant home is up, it can be configured for
    onboarding.

-   For secure use, a Username and Password must be given and the
    account is created.

-   Assign some name and appropriate location (time zone) of the home
    setup.

-   If there are any known devices in the network, those could be added.

-   Once the setup is done, we would notice the weather update on the
    home screen.

<br/>

<p align="Center">
  <img src="images/d2d9b88cd6173f157dab0796d855a6540feea4bd.png">
</p>

<br/>
<br/>

*A view of Home assistant dashboard running on Raspberry PI.*

## Configuring Gateway:

In this case we use DHCPv6 for address allocation of IP. Setting up
public IP for the server to run the OS to run on raspberry PI and for
the users to access the server.


<br/>

<p align="Center">
  <img src="images/61122515560a099b8a21cc4f68806e1fb8be10ee.png">
</p>

<br/>
<br/>


<br/>

<p align="Center">
  <img src="images/ede1ad9cbb51b560176423ace2cc8937e2b55e88.png">
</p>

<br/>
<br/>

## 

## Home Assistant Add-on: Mosquitto broker

### Installation

Follow the steps to get the add-on installed on the system:

1.  Navigate in your Home Assistant frontend
    to **Supervisor** -\> **Add-on Store**.

2.  Find the \"Mosquitto broker\" add-on and click it.

3.  Click on the \"INSTALL\" button.

### How to use

The add-on has a couple of options available. To get the add-on running:

1.  Start the add-on.

2.  Have some patience and wait a couple of minutes.

3.  Check the add-on log output to see the result.

Create a new user for MQTT via Home Assistant\'s
frontend **Configuration** -\> **Users (manage users)** , (i.e. not on
Mosquitto\'s **Configuration** tab). Notes:

1.  This name cannot be homeassistant or addon, those are reserved
    usernames.

2.  If you do not see the option to create a new user, ensure
    that **Advanced Mode** is enabled in your Home Assistant profile.

To use the Mosquitto as a broker, go to the integration page and install
the configuration with one click:

1.  Navigate in your Home Assistant frontend
    to **Configuration** -\> **Integrations**.

2.  MQTT should appear as a discovered integration at the top of the
    page

3.  Select it and check the box to enable MQTT discovery if desired, and
    hit submit.

## Configuring camera to home assistant OS:

The rpi_camera integration allows you to integrate the Raspberry Pi
camera into Home Assistant. But configuring it to Home Assistant
OS(HASSOS) is complicated compared to the core version. To configure
camera to HASSOS we need to make changes in the confix.txt file which is
located in the boot partition of the drive on raspberry pi.

The path of the file is: /mnt/boot/config.txt file

Step 1: **Increase the GPU memory to 128 MB**:

The camera needs more GPU memory than the default setting provides.
Increase the GPU memory to 128 MB where possible by adding the following
lines.

gpu_mem=128

Step 2: **Enable camera**

start_x=1 \# Setting start_x to 1 does exactly the same thing as the
following 2 lines that are commented out, but with reduced risk for
errors due to typos

\#start_file=start_x.elf

\#fixup_file=fixup_x.dat

disable_camera_led=1 \# This line is optional, if you don\'t want the
red LED on the camera to light while the camera is active.

Step 3: **Reboot the Host**

Go to system settings on the path
Configuration-\>Supervisor-\>System-\>Reboot Host from the UI.

Step 4: Integrating camera to UI

After reboot, an icon of motionEye will appear on the menu in which you
can configure the settings, username passwords and all camera related
settings. Use this username passwords to integrate the camera to the
dashboard. This finishes the integration of camera.


<br/>


<p align="Center">
  <img src="images/29580f7ac6276203d616f989e23ff359d364da47.png">
</p>


<br/>
<br/>



# 

 <a href="./IoT-Nodes">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 

 <a href="./Automations">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>