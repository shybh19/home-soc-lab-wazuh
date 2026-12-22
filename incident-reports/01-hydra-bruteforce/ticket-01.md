# Ticket #SOC-001



**Status:** Resolved


**Priority:** Medium


**Assigned to:** Shyam (Analyst)


**Opened:** 2026-12-03, \~08:05 (alert trigger time)


**Closed:** 2026-12-04, \~08:15 (containment and eradication verified)



**Summary:** Brute-force login attempts detected against win11-victim (Administrator account, disabled) from internal host 10.0.2.15, via RDP.



**Detection:** Wazuh rules 60122 ("Logon Failure – Unknown user or bad password") and 60204 ("Multiple Windows Logon Failures") fired within a \~5-second window; account lockout (rule 60115) also triggered.



**Actions taken:**

* Blocked source IP 10.0.2.15 at the Windows Firewall (inbound rule).
* Verified block effectiveness: zero new events from that IP in Wazuh after the rule was applied.
* Performed eradication checks (local accounts, scheduled tasks, running services, registry run keys) — no signs of compromise or persistence found.
* Confirmed Wazuh agent remained healthy throughout.



**Resolution:** Attack contained, no credential compromise, no persistence found, system verified clean and stable.



**Screenshots:**

![Firewall rule created](firewall-rule-created.png)
![Firewall rule verified](firewall-rule-verified.png)
![Hydra rerun after block](hydra-rerun-after-block.png)
![Wazuh zero results after block](wazuh-zero-results-after-block.png)
![Local accounts check](local-accounts-check.png)
![Scheduled tasks check](scheduled-tasks-check.png)
![Running services check](running-services-check.png)
![Registry Run keys check](registry-run-keys-check.png)
![Wazuh agent healthy](wazuh-agent-healthy.png)

