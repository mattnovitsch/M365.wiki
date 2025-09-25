# Summary
This dashboard will provide you with information on your Defender for Office environment, provides you with details on Malware, Phish, Spam, URL Clicks, Submissions and more. This information is pulled directly from the Microsoft Security API for your tenant.  The pages include(these are examples I could get from my lab so I couldn't get all the tabs filled:

* Overview
<img width="1428" height="799" alt="image" src="https://github.com/user-attachments/assets/41f1a834-ae26-4091-9da9-7708bfb33258" />

* Email Malware Detection
<img width="1426" height="803" alt="image" src="https://github.com/user-attachments/assets/9577ba41-394d-48dd-a769-4de0f77e3b37" />

* File Malware Detection
<img width="1426" height="800" alt="image" src="https://github.com/user-attachments/assets/90f28676-3bfa-4b8c-abd5-e13108eebdfe" />


* Phish Detections
<img width="1429" height="800" alt="image" src="https://github.com/user-attachments/assets/8a945588-bc6c-42cc-8227-84bb323712ef" />

* Spam Detections
<img width="1428" height="802" alt="image" src="https://github.com/user-attachments/assets/09b0da7a-dbbb-4b7d-8a18-fcc10d38be61" />

* URL Clicks
<img width="1428" height="801" alt="image" src="https://github.com/user-attachments/assets/773d136d-b8be-4066-8c8c-5047e273daf4" />

* Top Users/Senders
<img width="1426" height="800" alt="image" src="https://github.com/user-attachments/assets/0d2c098d-5790-4cd5-aa93-837b1567530f" />

* Submissions
<img width="1431" height="801" alt="image" src="https://github.com/user-attachments/assets/88d4a812-9229-479b-907b-d740ccbd9478" />

## Prerequisites
* PowerBI Desktop x64 or Power BI Report Server
* Power BI Pro License (if you want to publish for others in your organization to see)
* [MDO Dashboard](https://github.com/mattnovitsch/M365/blob/main/MDO/MDO%20Dashboard.pbit)

## Permissions
* You will need at least Security Reader to view this data.
* You can also get access via URBAC roles in Defender XDR, please work with your Defender Administrator.

## Steps
1. Open [MDO Dashboard](https://github.com/mattnovitsch/M365/blob/main/MDO/MDO%20Dashboard.pbit). <BR>
**Note: This will take a few minutes as its building the local database to generate the dashboards.**
2. During the first time logging in, the system will ask you about your credentials for the API calls. You will need to login with Entra account under Organizational Account. It should ask you twice for this report. <BR>
![image](https://github.com/user-attachments/assets/5201a7ab-c634-4c87-b50d-ecab342e40c7)

## References
I got this dashboard from here and updated it with somethings I think needed to be changed, like the maps for example: [MDODetectionDetailsv2.3.1(legacy)](https://github.com/Azure/Azure-Sentinel/blob/master/Tools/Microsoft%20Defender%20for%20Office%20365/Microsoft%20Defender%20for%20Office%20365%20Detection%20Details%20Report/MDO%20Detection%20Details%20Report%20v2.3.1(legacy).pbit)