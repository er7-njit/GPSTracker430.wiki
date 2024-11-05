# Tests for our Project

Functionality needed to be tested:
## **Network capability**

The ability for our device to connect to the internet and be able to transmit data to its destination. This test can be achieved by a simple ping test, followed by a verification that said data made it to its destination. If the device can ping google.com, for example, it can successfully reach the internet.

## **GPS Capability**

The ability for our device to successfully determine its GPS coordinates and store them in a variable in preparation to be sent to the cloud software. This functionality is checked by having the program that pulls the GPS coordinates print them and have it practically checked against Google Maps to ensure map accuracy.

## **Interpretation of GPS Data and Transmission to cloud**

The ability for our device to take the GPS data captured and communicate it to our cloud software, NextCloud PhoneTrack. This test is completed by ensuring that the script is correctly taking the GPS data in the variable from the GPS test and transmitting it consistently to the remote server. This test can be completed by checking the software and ensuring that the coordinate data is being received and interpreted on the map.

## **Battery Capacity**

Battery Capacity is more application specific, as some applications will not use a battery at all, however, in applications that will use a battery, ensuring that the battery does not drain quicker than the needed uptime in the application will be a good test to ensure that the needed battery capacity is present and available. This can be somewhat accurately predicted by observing the percentage loss over a period of time and using that data to predict how long the battery will last before needing recharging. The device should have predictable power usage given its consistent workload. 
