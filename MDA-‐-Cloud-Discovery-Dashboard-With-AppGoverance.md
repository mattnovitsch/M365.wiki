# Summary
Looking at the data from Cloud Discovery inside Defender XDR is great way to get visibility on what applications your users are using throughout their workday. This is great to help determine what you want to allow and block. Taking this a step further with data security, you can look at the applications then use Purview to determine what sensitive files/data can be used with those applications. This dashboard is a view into what your users are using to help you make that determination. Please remember to follow your security teams best practices when deploying.

CloudDiscovery-App
<img width="1434" height="844" alt="image" src="https://github.com/user-attachments/assets/111e58e6-4c19-477f-bb1a-abf850032ab7" />

CloudDiscovery-User
<img width="1433" height="836" alt="image" src="https://github.com/user-attachments/assets/72221cdb-4afc-49a3-abfb-1fd9123b604c" />

AppGov-Permissions
<img width="1438" height="838" alt="image" src="https://github.com/user-attachments/assets/8d9ad8c4-1353-4951-b5d2-ce04f4272831" />


## Perquisites
* [MDA-CloudDiscovery Dashboard](https://github.com/mattnovitsch/M365/blob/main/MDA/MDA-CloudDiscovery.pbit) 
* Tenant ID
* ClientID
* Client Secret
* Discovery Period

## Deployment Steps:
### Part 1: Create Entra Register application
1. Navigate to [Entra](https://entra.microsoft.com/)
2. Navigate to App registration, then click on New registration
<img width="1008" height="730" alt="image" src="https://github.com/user-attachments/assets/ce6c8dd0-73a6-4ea8-9046-d334e1e7b305" />

3. Give the registration something meaningful, I'll use MDA-CloudDiscoveryDashboard for the example. Click register
<img width="1180" height="563" alt="image" src="https://github.com/user-attachments/assets/e8ef2aa5-161a-4cb8-9620-53c36810cc42" />

4. Click on API Permissions then Add a permission
<img width="1575" height="727" alt="image" src="https://github.com/user-attachments/assets/b792d33f-5d83-424a-8883-4ce28c8d9867" />

5. There are 5 graph permissions we need to add. Select Microsoft Graph
<img width="824" height="478" alt="image" src="https://github.com/user-attachments/assets/cd4bebcf-0c50-481f-aa12-7c0a9eade5a5" />

6. We are doing this from an application, select application.
<img width="618" height="386" alt="image" src="https://github.com/user-attachments/assets/7ec34381-5d9a-4ece-90bf-5c35317f7da3" />

7. Search for these names and check each off. Click Grant Admin consent for <Your Org>
* Application.Read.All
* AuditLog.Read.All
* CloudApp-Discovery.Read.All
* DelegatedPermissionGrant.Read.all
* Directory.Read.All
<img width="1046" height="455" alt="image" src="https://github.com/user-attachments/assets/5b8fc51c-92d0-43e4-9314-f240feb80679" />

8. Click New client secret, fill out the Description to something meaningful so you know what it is later.

> Note: If you org uses certifications that will work also.
<img width="1347" height="591" alt="image" src="https://github.com/user-attachments/assets/11d4d82d-92cd-4ceb-83b2-464780044b75" />

9. Copy the value and save it in a good location
<img width="1081" height="257" alt="image" src="https://github.com/user-attachments/assets/2e02e36e-33bc-48c6-8e5f-8266003e3993" />

10. Click Overview to copy the client id and the tenatid.
<img width="940" height="386" alt="image" src="https://github.com/user-attachments/assets/c1cada3f-ce39-4e19-9236-51aa226bed0d" />

### Part 2: Deploying the dashboard:
1. Open [MDA-CloudDiscovery Dashboard](https://github.com/mattnovitsch/M365/blob/main/MDA/MDA-CloudDiscovery.pbit)
2. Fill in TenantID, ClientID, ClientSecret, and DiscoveryPeriod
> Note: DiscoveryPeriod format
* 7 days P7D
* 30 days P30D
* 90 days P90D
<img width="691" height="371" alt="image" src="https://github.com/user-attachments/assets/a28a1ad7-11e4-4ebf-b501-c6a06314bd64" />

3. This may take several minutes on this page as its loading multiple logs
<img width="489" height="372" alt="image" src="https://github.com/user-attachments/assets/496de10a-ca6c-466d-bb5f-14ac44989a7c" />

4. You will get prompted for login, just hit connect. The secret will be your connection entity.
<img width="697" height="270" alt="image" src="https://github.com/user-attachments/assets/438f24ff-ded5-4e7c-b139-44cd60025c85" />

It should load as seen in the screenshots at the top. Enjoy!
> Note: Since my lab is small, I have the data sets in MB, I did put in the tables GB columns you can use for larger data points.

## References:
* [Work with discovered apps via Graph API ](https://learn.microsoft.com/en-us/defender-cloud-apps/discovered-apps-api-graph)
* [Manage Microsoft Entra applications and service principals using Microsoft Graph](https://learn.microsoft.com/graph/api/resources/applications-api-overview)
* [List applications API](https://learn.microsoft.com/graph/api/application-list)
* [servicePrincipal resource type](https://learn.microsoft.com/graph/api/resources/serviceprincipal)
* [Get servicePrincipal](https://learn.microsoft.com/graph/api/serviceprincipal-get)
* [oAuth2PermissionGrant resource type](https://learn.microsoft.com/graph/api/resources/oauth2permissiongrant)
* [requiredResourceAccess resource type](https://learn.microsoft.com/graph/api/resources/requiredresourceaccess)
* [appRole resource type](https://learn.microsoft.com/graph/api/resources/approle)
* [List appRoleAssignments granted to a service principal](https://learn.microsoft.com/en-us/graph/api/serviceprincipal-list-approleassignments?view=graph-rest-1.0&tabs=http)
* [List signIns API](https://learn.microsoft.com/graph/api/signin-list)
* [Microsoft Entra audit logs API overview](https://learn.microsoft.com/en-us/graph/api/resources/azure-ad-auditlog-overview?view=graph-rest-1.0)
* [Service principal sign-ins](https://learn.microsoft.com/entra/identity/monitoring-health/concept-service-principal-sign-ins)
* [Non-interactive user sign-ins](https://learn.microsoft.com/entra/identity/monitoring-health/concept-noninteractive-sign-ins)
* [Service principal sign-in activity report](https://learn.microsoft.com/graph/api/reportroot-list-serviceprincipalsigninactivities?view=graph-rest-beta)
* [Microsoft Graph permissions reference](https://learn.microsoft.com/graph/permissions-reference)
* [Client-credentials authentication](https://learn.microsoft.com/entra/identity-platform/v2-oauth2-client-creds-grant-flow)
* [Microsoft Graph paging](https://learn.microsoft.com/graph/paging)
* [Microsoft Graph query parameters](https://learn.microsoft.com/graph/query-parameters)