_The purpose of this lab is to take empty boxes and build them up. _

We set up our firewall using two network adapters, WAN and LAN. We used pfsense to configure it on our workstation box. Our workstation and the rest of our boxes were just on the LAN. We originally added our workstations DNS to our firewall, 10.0.5.2, but when connecting it to AD I changed it to 10.0.5.5 which is AD's IP. The difference in this lab from others was that AD was separate from management, which threw me off. The set up was the same on AD other than installing Active Directory and the Forest. To install Active Directory use the command: "Install-WindowsFeature AD-Domain-Servuces -IncludeManagementTools" and for the Forest: "Install-ADDSForest -DomainName fatima.local". After the basic configuration of MGMT, make sure to log into the domain and not the local host, so AD's credentials. We installed features on MGMT under the remote server administration tools: AD DS and AD LDS Tools, DHCP Server Tools, DNS Server Tools, and File Services Tools. We added AD to our list of managed servers, created the ADM user and the normal user, and added our ADM user to the Domain Admins group. For DNS, we create a reverse lookup zone for our 10.0.5 network and made A records and PTR records for our fw, ad, and mgmt. Lastly just add workstation to the domain and check everything works and checks out.

**Issues: **

- I ran into some issues such as not being able to log in with my AD creds on our MGMT box. This resulted in me reverting back to the snapshots on every box to make sure I correctly did all the steps. 

- Another issue was getting the PTR records to show up. I did ask for help from a friend to figure this one out, but I was almost there! 

**Terms:**
- Query: A request for information
- Forest: Groups one or more domains, stores users or groups and provides authentication services.
- GUI: "Graphic User Interface", visual environment that performs actions without programming knowledge