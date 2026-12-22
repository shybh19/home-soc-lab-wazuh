# Incident Report 02 — Local Failed Logon (Wrong Password)

|Field|Value|
|-|-|
|**Date**|2026-12-03|
|**Source**|win11-victim itself (local console — not remote)|
|**Target**|win11-victim / `DESKTOP-K1U0N63` — `10.0.2.4`|
|**Target Account**|labuser|
|**Activity Observed**|Repeated incorrect password entry at the Windows lock screen|
|**Method**|Manual — locked the screen (Windows key + L) and entered the wrong password several times|
|**MITRE ATT\&CK**|T1110 — Brute Force (closest general mapping); Wazuh's rule 60122 itself maps to T1531 — Account Access Removal (Impact)|

## 

## 1\. Triage

The alerts here are the same rule as Incident 01 — **"Logon Failure – Unknown user or bad password"** (rule 60122, level 5) — but this time with no escalation to a "Multiple Windows Logon Failures" or "Account locked out" alert. Worth investigating to confirm the source, since the same rule can be triggered by very different activity (a remote attacker vs. a legitimate user mistyping their own password).

## 

## 2\. Scope — Who, What, When

|Field|Value|
|-|-|
|Source|Local console of win11-victim itself (loopback, `127.0.0.1`)|
|Target host|`DESKTOP-K1U0N63` (agent: win11-victim, `10.0.2.4`)|
|Target account|labuser|
|Alert bursts observed|\~09:02:00–09:03:00 and \~09:05:43–09:06:19|
|Total hits (15-min window, this agent)|24|
|Account lockout?|No|



**Screenshot — lock screen showing incorrect password message:**
![Wrong password lock screen](wrong-password-lockscreen.png)



**Screenshot — Wazuh alert list for this window:**
![Wazuh alerts](wazuh-wrongpassword-alerts.png)

## 

## 3\. Correlation and Key Distinguishing Detail



This is the same alert rule as the Hydra brute-force incident (60122), but the **event data tells a very different story** once you compare the two side by side:

|Field|Incident 01 (Hydra, remote)|Incident 02 (this report, local)|
|-|-|-|
|`logonType`|3 (network)|**2 (interactive)**|
|`ipAddress`|`10.0.2.15` (Kali)|**`127.0.0.1` (loopback — the machine itself)**|
|`workstationName` / `computer`|`kali` → `DESKTOP-K1U0N63`|**`DESKTOP-K1U0N63` → `DESKTOP-K1U0N63` (same machine both sides)**|
|`authenticationPackageName`|NTLM|**Negotiate**|
|`targetUserName`|Administrator|labuser|
|Escalation|Multiple Windows Logon Failures + Account Locked Out|**None — stayed below lockout threshold**|



A **logon type of 2 with a loopback source IP and a workstation name matching the target itself** is the signature of someone sitting at the physical (or virtual) console typing their own password wrong — not a remote attacker. This is the single most important field to check before treating any "Logon Failure" alert as an attack: **logon type and source IP/workstation name separate "user mistyped their password" from "someone is trying to break in remotely."**

Full event detail observed:

* `eventID`: 4625
* `computer` / `workstationName`: DESKTOP-K1U0N63
* `targetUserName`: labuser
* `authenticationPackageName`: Negotiate
* `logonType`: 2
* `ipAddress`: 127.0.0.1
* `failureReason`: %%2313 | `status`: 0xc000006d | `subStatus`: 0xc000006a (bad password, correct username)
* `subjectUserName`: DESKTOP-K1U0N63$ (the local machine account, as expected for a console logon)
* `rule.firedtimes`: 6



**Screenshot — expanded alert detail:**
![Wazuh alert detail 1](wazuh-wrongpassword-detail-1.png)
![Wazuh alert detail 2](wazuh-wrongpassword-detail-2.png)
![Wazuh alert detail 3](wazuh-wrongpassword-detail-3.png)

## 

## 4\. True Positive / False Positive

**Verdict:** False Positive (as a security incident) — True Positive (as a correctly-functioning alert).

**Reasoning:** The alert correctly fired on real failed-logon activity, so the detection itself worked as intended. But the *source* of that activity was the account owner mistyping their own password at the local console, not an external or unauthorized party. This is routine, benign user behavior, not an attack.

## 

## 5\. Impact Assessment

**Did any login succeed?** Yes — the correct password was entered afterward and the session resumed normally (not captured in a dedicated screenshot, but confirmed by continuing to use the VM).

**Impact:** None. No lockout occurred (attempts stayed under the threshold), no credentials were exposed to a third party, and the account owner regained access on their own.

## 

## 6\. Recommended Response

* No action required — this is expected, benign activity from the legitimate user.
* If this pattern repeated frequently for the same account, it would be worth checking in with the user (are they struggling to remember a recently changed password? is a saved/cached credential stale somewhere?), but a single short burst needs no escalation.
* Worth keeping as a **reference baseline**: this is what a "normal" failed-logon alert looks like, to compare against future alerts that might actually be malicious.

## 

## 7\. Summary

A short burst of "Logon Failure" alerts (rule 60122) on `win11-victim` turned out to be the local user mistyping their own password at the console, confirmed by the `logonType: 2`, loopback IP, and matching workstation name in the event data — all clearly different from the remote, network-based pattern seen in the Hydra brute-force incident (Incident 01). No lockout occurred and the user logged in successfully afterward. Classified as benign, routine activity, and kept as a useful contrast case for distinguishing real brute-force attempts from ordinary user error.

