# HP Laser ColorJet MFP 178/179fnw

This is a Zabbix 7.0 template cloned and adapted template from Printer HP Color LaserJet CP2025dn to work with HP Color Laser MFP 178/179fnw printer.

Update 8-12-2026: i
- Rewrote the template to use Low Level Discovery (LLD) to detect toners. Even tested this template on Zabbix 8.0, so you can use it in Zabbix 7 and 8!
- Added an extra item for showing uptime of the printer, this item is used for checking at a regular interval so we can trigger if the printer is offline/unreachable on SNMP for more than 30 minutes.


Feel free to use it!
