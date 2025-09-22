# Summary
This dashboard will provide you with your endpoint health status in the security portal, provide you with CVE vulnerabilities, and provide you with details on threats per endpoint. This information is pulled directly from the Microsoft Security API for your tenant.  The pages include:

* Overview
![image](https://github.com/user-attachments/assets/14f1e69d-cfb4-4f7e-bdca-3672d5dda1b5)

* Software Inventory
![image](https://github.com/user-attachments/assets/9677603c-1ac1-45d3-9edf-089d4344d861)

* CVEVulnerabilities
![image](https://github.com/user-attachments/assets/1860b36d-c167-4584-9202-2a462957c8a1)

* Alerts
![image](https://github.com/user-attachments/assets/56606e0a-ade1-4956-b11d-3b18d2381218)

* Unhealthy Endpoints
![image](https://github.com/user-attachments/assets/dcb618bf-388c-44dd-a9cf-d2a55db89c95)

* High Risk Endpoints
![image](https://github.com/user-attachments/assets/9f8c3ac0-9dc1-4668-af8d-30f3f12bfea1)

* Device Configuration
<img width="1157" height="651" alt="image" src="https://github.com/user-attachments/assets/b4fe77cf-156e-4288-9c49-38854a7786fe" />

* ASR Rules Deployed
<img width="1154" height="654" alt="image" src="https://github.com/user-attachments/assets/b2a176de-bc5b-4b29-a073-c1b0e24a5b4e" />





## Prerequisites
* PowerBI Desktop x64 or Power BI Report Server
* Power BI Pro License (if you want to publish for others in your organization to see)
* [Defender Dashboard](https://github.com/mattnovitsch/M365/blob/main/MDE/DefenderDashboard.pbit) 

## Steps
1. Open [Defender Dashboard](https://github.com/mattnovitsch/M365/blob/main/MDE/DefenderDashboard.pbit). <BR>
**Note: This will take a few minutes as its building the local database to generate the dashboards.**
2. During the first time logging in, the system will ask you about your credentials for the API calls. You will need to login with Entra account under Organizational Account. It should ask you twice for this report. <BR>
![image](https://github.com/user-attachments/assets/5201a7ab-c634-4c87-b50d-ecab342e40c7)
