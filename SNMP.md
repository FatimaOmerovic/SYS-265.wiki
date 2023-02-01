SNMP = Simple Network Management Protocol

Enabled SNMP services on pfSense. We used port 161, Location: Lakeside, Contact: Full name, and community string: SYS265. The interface binding was changed to LAN. On pfSense make sure to restart SNMP service. 

### On CentOS to install and test SNMP client:
install it on client:
* "sudo yum install net-snmp-utils"

test it on FW:
* "snmpwalk -Os -c SYS265 -v2c fw01-fatima system"

We remotely managed our linux servers using PuTTY or SSH. PuTTYing into web01, we run the install syntax and go into the file "/etc/snmp/snmpd.conf", clear it out and write:

com2sec myNetwork 10.0.5.0/24 SYS265
group myROGroup v2c myNetwork
view all included .1 80
access myROGroup "" any noauth exact all none none

Make sure to enable and start snmpd service, check the status of service and debug errors. Allow port 161/udp or the snmp service through the firewall permanently.

We installed SNMP service feature on AD01, and SNMP-Tools Remote Administrations feature on MGMT. We enabled remote management on AD01 and after we configured the firewall we were able to manage it on our MGMT server. On MGMT: PSSession into AD and write: 

"Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True"

### Lecture things related to lab:
A community string is basically a password, sent in clear text & defaulted to “public”, is used to access Read-Only resources. 

Trap: An alternative is to set a condition on the SNMP enabled device, where when a certain threshold is reached (ex: CPU temperature)


