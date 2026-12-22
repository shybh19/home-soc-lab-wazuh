# Kali Linux (Attacker) Setup

## 

## Overview

Kali Linux plays the role of the attacker in this lab, used to run reconnaissance and exploitation tools against the Windows victim VM.

## 

## Configuration

* OS type set to **Linux / Debian (64-bit)** in VirtualBox (Kali is Debian-based).
* RAM reduced from the default 4096 MB to 1536 MB, to leave enough memory for the Windows and Wazuh VMs running at the same time on a 16 GB host.
* CPUs reduced to 2.
* Video memory raised to 128 MB for a smoother desktop experience.
* Network adapter moved from plain NAT to **NAT Network → SOCLab**, so Kali can reach the Windows victim and Wazuh server directly.

## 

## Why NAT Network Instead of Plain NAT

Plain NAT isolates each VM — they can reach the internet but not each other. For Kali to attack the Windows VM, and for the Windows VM to reach Wazuh, all three machines need to be on the same internal network. VirtualBox's **NAT Network** feature provides this while still giving every VM internet access for downloads and updates.

## 

## RAM Management

Running all three VMs (Wazuh 4 GB + Windows 3–4 GB + Kali 1.5–2 GB) alongside the host's own usage on a 16 GB laptop.

## 

## Tools Used From Kali

* `hydra` — brute-force login testing (used against RDP on the Windows victim VM)

