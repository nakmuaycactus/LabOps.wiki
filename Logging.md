# Linux logging

## Syslog

## Apache

## Falco

## Auditd

## Auditbeat

# Windows logging

This is a guide on how to set it up manually because we haven't automated it yet.

## Log forwarding in the domain

## Group policy configuration for enriched logs

Some very important events - such as process creation (EVID 4688) - are disabled by default. The following table contains an ideal Group Policy setup for log sources. Each policy name will not only generate the event ID (EVID) stipulated but also other accompanying events that will aid investigations.

| Type | Policy path | Policy name | State | Module names |
|---|---|---|---|---|
|  EVID 800 | Computer Configuration\Policies\Administrative Templates\Windows Components\Windows PowerShell  |  Turn on Module Logging | Enabled  |  Microsoft.PowerShell.* <br><br> Microsoft.WSMan.Management <br><br> Active Directory |
|  CLI logs |  Computer Configuration\Policies\Administrative Templates\System\Audit Process Creation |  Include command line in process creation events |  Enabled |  N/A |
|  EVID 4624, 4625 |  Computer Configuration\Policies\Windows Settings\Security Settings\Advanced Audit Configuration\Audit Policies\Logon/Logoff | Audit Logon <br><br> Audit Logoff  | Success, Failure  | N/A  |
|  EVID 4662| Computer Configuration\Policies\Windows Settings\Security Settings\Advanced Audit Configuration\Audit Policies\DS Access  | Audit Directory Service Access  | Success, Failure  | N/A  |
|  EVID 4688 | Computer Configuration\Policies\Windows Settings\Security Settings\Advanced Audit Configuration\Audit Policies\Detailed Tracking  | Audit Process Creation  | Success, Failure  | N/A  |
|  EVID 4697 | Computer Configuration\Policies\Windows Settings\Security Settings\Advanced Audit Configuration\Audit Policies\System  | Audit Security System Extension  | Success, Failure  | N/A  |
|  EVID 4698 | Computer Configuration\Policies\Windows Settings\Security Settings\Advanced Audit Configuration\Audit Policies\Object Access  |   Audit Other Object Access Events |  Success, Failure | N/A |
|  EVID 4720, 4728, 4799 | Computer Configuration\Policies\Windows Settings\Security Settings\Advanced Audit Configuration\Audit Policies\Account Management  | Audit Security Group Management <br><br> Audit User Account Management  | Success, Failure  | N/A  |
|  EVID 4768, 4769, 4776 | Computer Configuration\Policies\Windows Settings\Security Settings\Advanced Audit Configuration\Audit Policies\Account Logon  | Audit Kerberos Authentication Service <br><br> Audit Kerberos Service Ticket Operations <br><br> Audit Credential Validation | Success, Failure  | N/A  |

