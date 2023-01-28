For this lab, we set up DHCP servers. I used pfsense on wks01. I first enabled DHCP on ad01 by going into the network settings and hitting (D) for DHCP and waited for it to change. I went into pfsense on wks01 and did the following:

- Enabled DHCP server on LAN interface

- Established a range from .150-.175

- Added my DNS server (10.0.5.5)

- Most important step: I saved those settings

On wks01, I changed the adapter settings and made it so it automatically obtains an IP. To confirm these changes happened, I opened cmd and typed "ipconfig /all" and saw it was enabled and within the ip range I set.