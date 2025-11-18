## \# Task 4 – Windows Firewall Configuration



\## Objective

To learn how to use Windows Defender Firewall and control network traffic by creating and testing firewall rules.



\## What I Did

1\. Opened \*\*Windows Defender Firewall >> Advanced Settings\*\*.

2\. Checked all existing \*\*Inbound Rules\*\*.

3\. Created a new rule to \*\*block TCP port 23 (Telnet)\*\*:

&nbsp;  - Rule Type: Port

&nbsp;  - Protocol: TCP

&nbsp;  - Port: 23

&nbsp;  - Action: Block the connection

&nbsp;  - Applied to: Domain, Private, Public

4\. Installed Telnet client using:

&nbsp;  dism /online /Enable-Feature /FeatureName:TelnetClient

5\. Tested the rule using:

&nbsp;  telnet my-ip 23

&nbsp;  The connection failed, confirming the firewall rule worked.

6\. Deleted the custom Telnet block rule to restore original settings.



\## Why This Is Done

\- To understand how firewall rules filter incoming traffic.

\- To learn how to block insecure ports (Telnet is unsafe).

\- To confirm firewall behavior by testing with Telnet.

\- To gain practical firewall configuration experience.



This task demonstrated how to create, test, and manage Windows Firewall rules. Blocking port 23 successfully prevented Telnet access, confirming that the firewall is actively protecting the system.



