# 1.Azure VM


# 2.Azure Arc VM
## Update via Azure Arc portal 
![image](https://github.com/user-attachments/assets/20066976-0432-4a4b-af23-46cf2e9dffb0)


## Update via API
Step1: Visit and logon 

https://learn.microsoft.com/en-us/rest/api/hybridcompute/machine-extensions/create-or-update?view=rest-hybridcompute-2024-07-10&tabs=HTTP#code-try-0

Step2: Type the required fields and body as instructed.

Body example:

```json
{
   "name": "MicrosoftDnsAgent",
   "type": "Microsoft.HybridCompute/machines/extensions",
   "location": "japaneast", //replace wth region of arc vm
   "properties": {
       "autoUpgradeMinorVersion": true,
       "publisher": "Microsoft.Sentinel.AzureMonitorAgentExtensions",
       "type": "MicrosoftDnsAgent",
       "typeHandlerVersion": "1.4.6",
   }
}

```

![image](https://github.com/user-attachments/assets/f696db9d-295f-4d76-b2f1-03406f97e167)



# 3.Uninstall extension for Arc VM
![image](https://github.com/user-attachments/assets/1d0f66ac-9493-4c77-927a-46eb653cdb70)
