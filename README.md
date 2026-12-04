# Wazuh SIEM Web Reconnaissance Detection Lab

## Overview
This home lab covers deploying **Wazuh SIEM (v4.14.11)** on an Ubuntu VirtualBox VM (`esther-pc-VirtualBox`), configuring Apache access log ingestion, simulating directory enumeration from **Kali Linux**, and verifying the resulting alerts in **Wazuh Threat Hunting**.

---

## Lab Environment & Network
* **Target & Wazuh Manager/Dashboard VM:** Ubuntu (`esther-pc-VirtualBox`), Host-Only IP `192.168.56.102` (`enp0s8`), NAT interface `10.0.2.15/24` (`enp0s3`)
* **Attacker VM:** Kali Linux (`angelika@kali`) on the `192.168.56.0/24` Host-Only network
* **Tools Used:** Wazuh v4.14.11, Apache2, Gobuster v3.8, `dirb/common.txt` wordlist

---

## Step-by-Step Execution

### 1. System Preparation & Wazuh v4.14.11 Installation
* Resolved APT repository signature warnings and missing package dependencies (`apt-transport-https`, `gnupg`, etc.) before running the installer.
* Deployed Wazuh v4.14.11 (indexer, manager, Filebeat, and dashboard) using:
  ```bash
  sudo bash ./wazuh-install.sh -a -i
Logged into the Wazuh web interface at https://192.168.56.102 and verified API/dashboard connectivity.

2. Apache Log Ingestion
Added an Apache <localfile> entry to /var/ossec/etc/ossec.conf on 192.168.56.102:
<localfile>
  <log_format>apache</log_format>
  <location>/var/log/apache2/access.log</location>
</localfile>
Validated configuration syntax with /var/ossec/bin/wazuh-analysisd -t and restarted wazuh-manager.

3. Directory Enumeration with Gobuster
Ran a directory scan from Kali Linux against http://192.168.56.102:
gobuster dir -u [http://192.168.56.102](http://192.168.56.102) -w /usr/share/wordlists/dirb/common.txt

Discovered Paths (4,613 total wordlist entries tested):

/index.html — HTTP 200 (Size: 10671)

/javascript — HTTP 301 (Size: 321, redirects to /javascript/)

/.htpasswd — HTTP 403 (Size: 279)

/.htaccess — HTTP 403 (Size: 279)

/.hta — HTTP 403 (Size: 279)

/server-status — HTTP 403 (Size: 279)

Detection Results
Wazuh View: Threat Hunting → Events (manager.name: esther-pc-VirtualBox)

Alert Spike: 4,606 hits recorded around Dec 3, 2026 @ 16:58:31.233

Rule Triggered: Rule ID 31101 — Web server 400 error code. (Level 5)

Conclusions
Log Pipeline Works End-to-End: Apache access logs from 192.168.56.102 were reliably ingested and alerted on in Wazuh.

Automated Scans Create Clear Spikes: A single Gobuster run against common.txt produced over 4,600 events in one burst, making reconnaissance easy to spot in Threat Hunting.

Baseline Exposure & Hardening: Public access was limited to /index.html and /javascript, while /.htaccess, /.htpasswd, /.hta, and /server-status returned 403. In production, high-frequency error bursts from one IP should be correlated for escalation and response.
