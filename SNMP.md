SNMP = Simple Network Management Protocol

Enabled SNMP services on pfSense. We used port 161, Location: Lakeside, Contact: Full name, and community string: SYS265. The interface binding was changed to LAN. On pfSense make sure to restart SNMP service. 

### On CentOS to install and test SNMP client:
sudo yum install net-snmp-utils

test it on FW: _snmpwalk -Os -c SYS265 -v2c fw01-fatima system_
