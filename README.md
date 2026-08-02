# Scanning----Enumeration
##  Scanning and Services (Concepts)

### 🔍 Summary & Evidence
- **Vulnerability Scanning with Tenable Nessus:** Executed a scan policy on a test virtual environment (Windows 7), identifying issues in TLS/SSL, HTTP servers, and open ports.
- **Controlled Exploitation (Metasploit Framework):** 
  - Utilized the `auxiliary/scanner/smb/smb_ms17_010` module, confirming the **EternalBlue (MS17-010)** vulnerability on Windows 7 Professional (Port 445).
  - Successfully exploited the target to spawn a remote shell session and VNC access (`vncinject`).
  - Injected the `windows/x64/messagebox` payload to display a custom pop-up message on the victim machine.

### 🧱 Recommended Hardening Measures
1. **Apply Security Patches:** Immediately install Microsoft's MS17-010 security patch (KB4012212).
2. **Disable SMBv1 Protocol:** Force the exclusive use of SMBv2 or SMBv3 across the internal network.
3. **Segmentation & Firewall:** Block incoming connections to TCP ports 139 and 445 from unauthorized networks.

---

<img width="878" height="789" alt="image" src="https://github.com/user-attachments/assets/0a72ee95-d6a9-41c6-8a3a-0ed571f5b6d0" />

---

<img width="881" height="770" alt="image" src="https://github.com/user-attachments/assets/c2eba5a6-e937-483d-b73a-1ceda7db373f" />

---

##  Enumeration + Finding Classification

### 🔍 Summary & Evidence
- **Post-Exploitation & Credential Extraction:** Obtained a `Meterpreter` session as `SYSTEM`. Executed the `creds all` / `mimikatz` command to extract NTLM hashes (`crlabsec`) and stored credentials from memory (wdigest/SSP).
- **Process Migration:** Successfully migrated the Meterpreter process to `notepad.exe` (PID 2360) to maintain persistence and evade detection.
- **Windows Firewall Manipulation:** Disabled and subsequently reactivated the firewall using `netsh advfirewall set allprofiles state on/off` commands.
- **Payload Generation & Malware Analysis:** Created a malicious executable `trojan.exe` using `msfvenom` (`windows/x64/meterpreter/reverse_tcp`) and cross-checked samples on platforms like MalwareBazaar and VirusTotal.

### 📊 Classification of Findings

| Finding | Classification | Justification |
| :--- | :---: | :--- |
| **Vulnerability MS17-010 (EternalBlue)** | **Critical** | Allows unauthenticated remote code execution (RCE) with SYSTEM privileges. |
| **WDigest Credentials Stored in Memory** | **High** | Allows plaintext password extraction directly from the LSASS process. |
| **SMBv1 Protocol Enabled** | **High** | Obsolete protocol prone to interception and remote exploitation attacks. |
| **Unsigned Executables (msfvenom payloads)** | **Medium** | Facilitates execution of suspicious binaries if AppLocker/WDAC rules are absent. |
| **Host Firewall Temporarily Disabled** | **Medium** | Reduces defense-in-depth layers, leaving all local services exposed. |

- **Potential False Positive:** Alerts on RPC dynamic ports (49152-49157) classified as malicious activity. These typically represent standard behavior for Windows Remote Procedure Call services.


<img width="913" height="823" alt="image" src="https://github.com/user-attachments/assets/006dd08a-fc94-4266-8219-4b20b133490b" />


---


<img width="849" height="305" alt="image" src="https://github.com/user-attachments/assets/4bef6a93-f1ef-4a41-9b26-d7f04f161fb0" />

---

<img width="728" height="827" alt="image" src="https://github.com/user-attachments/assets/b3e06cc0-99b9-44f5-bbf4-203d8fd9f6f8" />


---

<img width="716" height="829" alt="image" src="https://github.com/user-attachments/assets/e7075b32-6dab-4426-b0ca-fb0ac2c1a7af" />

---

<img width="740" height="720" alt="image" src="https://github.com/user-attachments/assets/0f23e3ae-8a9a-431f-8a6b-1a89528d4766" />

---

<img width="1014" height="701" alt="image" src="https://github.com/user-attachments/assets/be858323-af98-474c-9d64-bdab78dc066e" />


---

<img width="847" height="545" alt="image" src="https://github.com/user-attachments/assets/430436d4-d84d-450d-b189-d9df6ba92e0c" />


---

