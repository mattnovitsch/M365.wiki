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



## Prerequisites
* PowerBI Desktop x64 or Power BI Report Server
* Power BI Pro License (if you want to publish for others in your organization to see)
* [Defender Dashboard](https://github.com/mattnovitsch/M365/blob/main/MDE/DefenderDashboard.pbit)
* [Turn on Diagnostic Settings(optional)](https://github.com/mattnovitsch/M365/wiki/Turn-on-Azure-AD-logs) 

## Steps
1. Open [MDE Dashboard](https://github.com/mattnovitsch/M365/blob/main/MDEDashboard.pbit). <BR>
**Note: This will take a few minutes as its building the local database to generate the dashboards.**
2. Select any data set from the Fields column on the right and select Edit Query. <BR>
![](https://github.com/mattnovitsch/M365/blob/main/MDE/MDE1.jpg) 
3. Click AADSignons on the left hand side where it says Queries then select Advance Editor at the top. 
![](https://github.com/mattnovitsch/M365/blob/main/MDE/MDE2.jpg) 
4. Open the first PowerBIQuery.txt file you saved from the [Azure AD Signon Logs.](https://github.com/mattnovitsch/M365/wiki/Turn-on-Azure-AD-logs). 
5. Copy all the content and paste it in the Advance Editor then click done.
* Note:  there is a GUID that changes per workspace in here.
![](https://github.com/mattnovitsch/M365/blob/main/MDE/MDE3.jpg) 
6. Click AADSignon-Noninteractive on the left hand side where it says Queries then select Advance Editor at the top. 
7. Open the second PowerBIQuery.txt file you saved from the [Azure AD Signon Logs.](https://github.com/mattnovitsch/M365/wiki/Turn-on-Azure-AD-logs). 
8. Copy all the content and paste it in the Advance Editor then click done.
* Note:  there is a GUID that changes per workspace in here.
![](https://github.com/mattnovitsch/M365/blob/main/MDE/MDE4.jpg) 
9. Click Close & Apply when finished. <BR>
![](https://github.com/mattnovitsch/M365/blob/main/MDE/MDE5.jpg) 

Once the data has been refreshed you should see something like these. <BR> 
* Note: There is a unhealthy Endpoint page that I was not able to populate due to the fact that it requires loading viruses and malware on the system and I'm sure Microsoft Security wouldn't like that much.

![](https://github.com/mattnovitsch/M365/blob/main/MDE/MDED1.jpg)<br>
![](https://github.com/mattnovitsch/M365/blob/main/MDE/MDED2.jpg)<br>
![](https://github.com/mattnovitsch/M365/blob/main/MDE/MDED3.jpg)<br>
![](https://github.com/mattnovitsch/M365/blob/main/MDE/MDED4.jpg)<br>
![](https://github.com/mattnovitsch/M365/blob/main/MDE/MDED5.jpg)<br>
![](https://github.com/mattnovitsch/M365/blob/main/MDE/MDED6.jpg)<br>
![](https://github.com/mattnovitsch/M365/blob/main/MDE/MDED7.jpg)<br>
 