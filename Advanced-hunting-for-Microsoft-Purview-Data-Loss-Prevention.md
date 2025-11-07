# Summary
If you are looking to query your Purview data using KQL, good news that data is sent using the Cloud App connector. What I will be covering is the reporting of files with Sensitive Information Types(SIT) being access, printed, and copied to removeable media.

## Prerequisites
* Purview Deployed
* Microsoft Defender for Cloud Apps Deployed

## Hunting
1. This query fill identify all files that have a SIT assigned to them.

Query:  <BR>
let AppEvents = (CloudAppEvents <BR>
| where parse_json(tostring(RawEventData.SensitiveInfoTypeData)) != "" <BR>
| where parse_json(tostring(RawEventData.SensitiveInfoTypeData)) != "[]" <BR>
| extend sit = parse_json(tostring(RawEventData.SensitiveInfoTypeData)) <BR>
| mv-expand sit <BR>
| extend UserId = tolower(RawEventData.UserId) <BR>
| extend SensitiveInfoTypeName = tostring(sit.SensitiveInfoTypeName) <BR>
| extend document = tostring(RawEventData.ObjectId) <BR>
); <BR>
AppEvents <BR>
| extend ObjectId = tostring(RawEventData.ObjectId) <BR>
| extend DeviceName = tostring(RawEventData.DeviceName) <BR>
| extend Application = tostring(RawEventData.Application) <BR>
| summarize count = count() by document,Application,SensitiveInfoTypeName,ActionType,DeviceName <BR>

![image](https://github.com/user-attachments/assets/6285341d-d8d4-443a-9310-0256c1de993b)


***

2. This query will list all the files that were copied to removable media.

Query: <BR>
//Files that were copied to Removable Media with SIT data <BR>
let FileswithSITLabel=CloudAppEvents <BR>
| where ActionType contains "FileCopiedToRemovableMedia" <BR>
| extend RawEventDataObject = parse_json(RawEventData) <BR>
| extend SourceFileName = RawEventDataObject.ObjectId <BR>
| extend UserName = RawEventDataObject.UserId <BR>
| where parse_json(tostring(RawEventData.SensitiveInfoTypeData)) != "" <BR>
| where parse_json(tostring(RawEventData.SensitiveInfoTypeData)) != "[]" <BR>
| extend sit = parse_json(tostring(RawEventData.SensitiveInfoTypeData)) <BR>
| mv-expand sit <BR>
| extend SensitiveInfoTypeName = tostring(sit.SensitiveInfoTypeName) <BR>
| project Timestamp, ActionType,SourceFileName,SensitiveInfoTypeName; <BR>
CloudAppEvents <BR>
| where ActionType contains "FileCopiedToRemovableMedia" <BR>
| extend RawEventDataObject = parse_json(RawEventData) <BR>
| extend SourceFileName = RawEventDataObject.ObjectId <BR>
| extend SourceFileName = tostring(SourceFileName) <BR>
| extend UserName = RawEventDataObject.UserId <BR>
| extend DestinationFilePath = RawEventDataObject.TargetFilePath <BR>
| where parse_json(tostring(RawEventData.RemovableMediaDeviceAttributes)) != "" <BR>
| where parse_json(tostring(RawEventData.RemovableMediaDeviceAttributes)) != "[]" <BR>
| extend RemovableMediaDeviceAttributes = parse_json(tostring(RawEventData.RemovableMediaDeviceAttributes)) <BR>
| extend RemovableMediaDeviceAttributes = parse_json(RemovableMediaDeviceAttributes) <BR>
| extend MediaManufacturer = RemovableMediaDeviceAttributes.Manufacturer <BR>
| extend MediaModel = RemovableMediaDeviceAttributes.Model <BR>
| extend MediaSerialNumber = RemovableMediaDeviceAttributes.SerialNumber <BR>
| join kind=leftouter (FileswithSITLabel <BR>
    | extend SourceFileName = tostring(SourceFileName) <BR>
    | project Timestamp, SourceFileName, SensitiveInfoTypeName <BR>
) on Timestamp, SourceFileName <BR>
| project Timestamp, ActionType,SourceFileName,DestinationFilePath,SensitiveInfoTypeName, MediaManufacturer, MediaModel, MediaSerialNumber,UserName, City, CountryCode, IPAddress  <BR>
![image](https://github.com/user-attachments/assets/78df61e5-f711-459f-8821-9fef178df08a)


***
3. This query will let you know what files have been printed.

Query:  <BR>
let FileswithSITLabel=CloudAppEvents  <BR>
| where ActionType contains "FilePrinted"  <BR>
| extend RawEventDataObject = parse_json(RawEventData)  <BR>
| extend SourceFileName = RawEventDataObject.ObjectId  <BR>
| extend UserName = RawEventDataObject.UserId  <BR>
| where parse_json(tostring(RawEventData.SensitiveInfoTypeData)) != ""  <BR>
| where parse_json(tostring(RawEventData.SensitiveInfoTypeData)) != "[]"  <BR>
| extend sit = parse_json(tostring(RawEventData.SensitiveInfoTypeData))  <BR>
| mv-expand sit  <BR>
| extend SensitiveInfoTypeName = tostring(sit.SensitiveInfoTypeName)  <BR>
| project Timestamp, ActionType,SourceFileName,SensitiveInfoTypeName;  <BR>
CloudAppEvents  <BR>
| where ActionType contains "FilePrinted"  <BR>
| extend RawEventDataObject = parse_json(RawEventData)  <BR>
| extend SourceFileName = RawEventDataObject.ObjectId  <BR>
| extend SourceFileName = tostring(SourceFileName)  <BR>
| where parse_json(tostring(RawEventData.PolicyMatchInfo)) != ""  <BR>
| where parse_json(tostring(RawEventData.PolicyMatchInfo)) != "[]"  <BR>
| extend PolicyMatchInfo = parse_json(tostring(RawEventData.PolicyMatchInfo))  <BR>
| extend PolicyMatchInfo = parse_json(PolicyMatchInfo)  <BR>
| extend PolicyName = PolicyMatchInfo.RuleName  <BR>
| extend UserName = RawEventDataObject.UserId  <BR>
| extend TargetPrinterName = RawEventData.TargetPrinterName  <BR>
| join kind=leftouter (FileswithSITLabel  <BR>
    | extend SourceFileName = tostring(SourceFileName)  <BR>
    | project Timestamp, SourceFileName, SensitiveInfoTypeName  <BR>
) on Timestamp, SourceFileName  <BR>
| project Timestamp, ActionType,SourceFileName,SensitiveInfoTypeName, PolicyName,TargetPrinterName,UserName, City, CountryCode, IPAddress  <BR>
![image](https://github.com/user-attachments/assets/e218c9d1-8d7f-404a-87f2-be5d73d5e124)

## References
* [Investigate data loss prevention alerts with Microsoft Defender XDR](https://learn.microsoft.com/en-us/defender-xdr/dlp-investigate-alerts-defender)
* [Investigate insider risk threats in the Microsoft Defender portal](https://learn.microsoft.com/en-us/defender-xdr/dlp-investigate-alerts-defender)
* [Advanced hunting for Microsoft Purview Data Loss Prevention (DLP) incidents](https://techcommunity.microsoft.com/blog/microsoft-security-blog/advanced-hunting-for-microsoft-purview-data-loss-prevention-dlp-incidents/3821330)
* [KQL SITReporting file](https://github.com/mattnovitsch/M365/blob/main/KQL/MDA/PurviewSITReporting.txt)