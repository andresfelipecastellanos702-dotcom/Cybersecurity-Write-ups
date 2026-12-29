
## Objective
In this room I learned what Splunk is and what it is used for.

## Tools and log source
I used Splunk with a JSON file of VPN logs.

## Investigation
First, I learned the basics of Splunk and how to search in it.
Then I uploaded the VPN logs and saved them in an index called vpn_logs.
![](Captura%20de%20pantalla%202026-12-29%20141805%203.png)

![](Captura%20de%20pantalla%202026-12-29%20142942%204.png)

After that, I searched how many events came from one IP address.

![](Captura%20de%20pantalla%202026-12-29%20143502%202.png)

With this search I could see how many events in the VPN logs came from that IP

## What I learned
- How to upload a log file to Splunk
- How to filter events by a field
- How to count results with stats