
## Objective
In this room I learned what Splunk is and what it is used for.

## Tools and log source
I used Splunk with a JSON file of VPN logs.

## Investigation
First, I learned the basics of Splunk and how to search in it.
Then I uploaded the VPN logs and saved them in an index called vpn_logs.
<img width="1917" height="717" alt="Captura de pantalla 2026-12-29 141805" src="https://github.com/user-attachments/assets/59ad3959-47ea-4ec5-80f2-633835f03d03" />


<img width="687" height="292" alt="Captura de pantalla 2026-12-29 142942" src="https://github.com/user-attachments/assets/f58a625f-6a06-4c5d-aebf-03ad61a7ef5d" />

After that, I searched how many events came from one IP address.

<img width="1367" height="207" alt="Captura de pantalla 2026-12-29 143502" src="https://github.com/user-attachments/assets/c730a8dd-7d99-4405-ba37-a0839d78544d" />

With this search I could see how many events in the VPN logs came from that IP

## What I learned
- How to upload a log file to Splunk
- How to filter events by a field
- How to count results with stats
