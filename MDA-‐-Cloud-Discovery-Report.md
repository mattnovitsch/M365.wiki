# Summary
This report generates two CSV files. First one is a list of all your discovered applications, and the second one is the usage report for said applications.

Discovered Applications Example:
<img width="1226" height="542" alt="image" src="https://github.com/user-attachments/assets/0db850dd-7182-40dd-81dd-06eab142bacb" />

Details User Report of Applications:
<img width="1226" height="542" alt="image" src="https://github.com/user-attachments/assets/8e44a52d-ef5b-47ad-a7d2-7f40d96f2ed6" />

## Prerequisites
[MDA-CloudDiscovery Script](https://github.com/mattnovitsch/M365/blob/main/MDA/MDA-CloudDiscovery%20-%20Template.ps1)

## Graph Permissions
* CloudApp-Discovery.Read.All
<img width="1027" height="222" alt="image" src="https://github.com/user-attachments/assets/2ac2ace1-e313-4d5f-95a8-9ccd677a90a1" />

## Disclaimer
This script uses Client Secrets with limited Graph API Permissions meant for "Art of the Possible". Please feel free to update the Client Secret to your organizational requirements.

## References
* [Microsoft Defender for Cloud apps API](https://learn.microsoft.com/en-us/graph/api/resources/security-cloudappdiscovery-overview?view=graph-rest-beta)
