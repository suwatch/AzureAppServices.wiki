This explains what the client ip is expected for inbound to and outbound from App Services.

### Inbound Client Ip accessing App Services
For clients not running in Azure environment, the client ip is a typical outbound ip from their environments.  It would be the same (or similar) to what one can see when browses to those 'what is my ip' services (just google that term).

For clients running in Azure environment, there are 3 scenarios.   For simplicity, we will use Azure VM as an example of clients.  You can replace the VM keyword with any Azure service such as Azure Frontdoor accessing App Service.

- VM not in Vnet/Subnet.   In this case, it is the public outbound ip address of the VM.   This would be the same if one runs 'what is my ip' service from the VM.
- VM in Vnet/Subnet **without** Microsoft.Web Service Endpoint enabled AND **without** PrivateLink setup to App service.  It is the same as above.
- VM in Vnet/Subnet **with** Microsoft.Web Service Endpoint enabled OR **with** PrivateLink setup to App service.  The client ip will be IPv6 embedded with Vnet/Subnet and private IP info.   On the app, the REMOTE_ADDR (client ip) will be internal private ip of the VM (aka. CA or Client Address of IPv6 package).

### Outbound Ip from App Services
When App Services access the other services not running in Azure (ie. google.com), the outbound ip (to put another way, the client ip showing up on google.com) will be the **Possible Outbound IP addresses** listed on the Azure Portal. 

For services running in Azure environment, there are 4 scenarios.   For simplicity, we will use Azure Storage as an example of services accessed by App Service.  You can replace the Azure Storage with any Azure service such as SQL Azure or Keyvault accessed by App Services.


- Azure Storage is not in Vnet/Subnet.  In this case, it is App Services **Possible Outbound IP addresses**.
- [TODO]
