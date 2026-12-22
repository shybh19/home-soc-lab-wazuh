# Incident Report 01 — Hydra Brute-Force Attack Detection

|Field|Value|
|-|-|
|**Date**|2026-12-03|
|**Source**|Kali Linux — `10.0.2.15` (workstation name: `kali`)|
|**Target**|win11-victim / `DESKTOP-K1U0N63` — `10.0.2.4`|
|**Target Account**|Administrator|
|**Activity Observed**|Brute-force login attempts (RDP)|
|**Tool Used**|Hydra v9.7|
|**Command**|`hydra -l Administrator -P /usr/share/wordlists/rockyou.txt rdp://10.0.2.4`|
|**MITRE ATT\&CK**|T1110.001 — Brute Force: Password Guessing; Wazuh's rule 60122 itself maps to T1531 — Account Access Removal (Impact)|

## 

## 1\. Triage

The alert that stood out was **"Multiple Windows Logon Failures"** (rule 60204, level 10) alongside a follow-up **"User account locked out (multiple login errors)"** (rule 60115, level 9). Both are well above routine background noise (service/software alerts sit at level 3), so this was immediately worth investigating.

## 

## 2\. Scope — Who, What, When

|Field|Value|
|-|-|
|Source IP|`10.0.2.15` (Kali)|
|Target host|`DESKTOP-K1U0N63` (agent: win11-victim, `10.0.2.4`)|
|Target account|Administrator|
|Hydra run (attacker side)|2026-12-03, 08:05:41 – 08:05:53|
|Logon-failure alerts (defender side)|2026-12-03, 08:05:48 – 08:05:53|
|Account lockout event|2026-12-03, 08:05:53|

The attacker-side and defender-side timestamps line up closely — the alerts fall inside the window Hydra was actively running, and the account lockout occurs right at the point Hydra's own run ended.

**Screenshot — Kali attack output:**
![Hydra output](hydra-kali-output.png)



## 3\. Correlation

Within roughly a 5-second window, multiple **"Logon Failure – Unknown user or bad password"** events (rule 60122, level 5) fired against the same target account (`Administrator`) on the same host, all from source IP `10.0.2.15`. Wazuh's own aggregation rule confirmed the pattern by firing **"Multiple Windows Logon Failures"** (rule 60204, level 10) over the same events, and the repeated failures culminated in an account lockout.



Event detail (from the 4625 "An account failed to log on" event):

* `eventID`: 4625
* `computer`: DESKTOP-K1U0N63
* `targetUserName`: Administrator
* `authenticationPackageName`: NTLM
* `logonType`: 3 (network logon — consistent with RDP)
* `failureReason`: %%2313 (Unknown user name or bad password)
* `status` / `subStatus`: 0xc000006d / 0xc000006a (bad username or authentication information)
* `ipAddress` (client): 10.0.2.15
* `workstationName`: kali
* `eventRecordID`: 19387
* `systemTime`: 2026-12-03T02:35:49Z (UTC) — 08:05:49 local (IST)



**Rule detail (rule 60122):**

* `rule.groups`: windows, windows\_security, authentication\_failed
* `rule.firedtimes`: 9
* `rule.mitre.id`: T1531, `rule.mitre.tactic`: Impact, `rule.mitre.technique`: Account Access Removal
* `rule.nist_800_53`: AU.14, AC.7 | `rule.pci_dss`: 10.2.4, 10.2.5 | `rule.hipaa`: 164.312.b



**Screenshot — alert overview (events around the attack window):**
![Wazuh alert overview](wazuh-events-overview.png)



**Screenshot — alert list filtered to the target agent (`agent.ip: 10.0.2.4`):**
![Wazuh filtered by target](wazuh-filtered-by-target.png)



**Screenshot — expanded alert detail (event data fields):**
![Wazuh alert detail 1](wazuh-alert-detail-1.png)
![Wazuh alert detail 2](wazuh-alert-detail-2.png)
![Wazuh alert detail 3](wazuh-alert-detail-3.png)

### 

### A note on attacker-side vs. defender-side evidence

Hydra's own output reported total failure — `[ERROR] freerdp: The connection failed to establish`, repeated, ending in `0 of 1 target completed, 0 valid password found`. Taken at face value, this looks like the attack never reached the target. However, the Windows Security log on `win11-victim` shows real, repeated authentication failures and an account lockout from the same source IP in the same window. **The defender-side log is the authoritative record here, not the attacker's own tool output** — the connection attempts did reach Windows and were processed (and failed/errored out) even though Hydra's client-side view of the session looked like a clean failure. This is a useful reminder not to assume "no impact" just because an offensive tool reports an error.

## 

## 4\. True Positive / False Positive

**Verdict:** True Positive — expected lab activity.

**Reasoning:** Source IP matches the known Kali attacker VM, the target account and timing are consistent with an automated credential-guessing tool, and the pattern (repeated failures, single account, single source, seconds apart, followed by lockout) matches the brute-force technique.

## 

## 5. Impact Assessment

**Did any login succeed?** No. No Event ID 4624 (successful logon) was observed in this window.

**Impact:** No credential was compromised. Wazuh raised an account lockout alert (rule 60115, level 9), but the built-in Administrator account is disabled, so no legitimate user lost access.

**Risk:** If the account were enabled and had a weak password, repeated guessing over RDP could lead to a compromise or lock out a legitimate administrator.

## 

## 6. Containment

Blocked the source IP with a Windows Firewall inbound rule on 2026-12-04:

```powershell
New-NetFirewallRule -DisplayName "Block-Kali-Attacker" -Direction Inbound -RemoteAddress 10.0.2.15 -Action Block
```

![Firewall rule created](firewall-rule-created.png)
![Firewall rule verified](firewall-rule-verified.png)

Reran Hydra to test the block. Wazuh showed no new events from 10.0.2.15. Hydra's errors alone do not prove the block worked, since it also reported errors during the original attack.

![Hydra rerun after block](hydra-rerun-after-block.png)
![Wazuh zero results after block](wazuh-zero-results-after-block.png)

## 7. Eradication

Checked local accounts, scheduled tasks, running services and registry Run keys. No signs of compromise or persistence were found.

![Local accounts check](local-accounts-check.png)
![Scheduled tasks check](scheduled-tasks-check.png)
![Running services check](running-services-check.png)
![Registry Run keys check](registry-run-keys-check.png)

## 8. Recovery

Confirmed the Wazuh agent was still running. No password reset was needed because no successful logon was observed.

![Wazuh agent healthy](wazuh-agent-healthy.png)

## 9. Recommendations

- Review the account lockout threshold.
- Limit RDP access to trusted hosts only.

## 10. Lessons Learned

- Defender logs can show activity that the attacker's tool output suggests never happened.
- Verify containment from the SIEM, not only from the attacking machine.

## 11. Summary

A brute-force attempt from 10.0.2.15 targeted the Administrator account on win11-victim via RDP. No successful logon was observed. The source IP was blocked, and no persistence was found.



