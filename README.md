# -Hands-On-Gaining-Access-to-the-System
# Gaining Access to System – CEH Lab

This project demonstrates a complete system hacking lifecycle in a controlled lab environment.

## 🔥 Objectives
- Capture user credentials
- Crack password hashes
- Identify weak passwords
- Exploit system vulnerabilities
- Gain and maintain system access

## 🛠️ Tools Used
- Responder
- John the Ripper
- L0phtCrack
- Exploit-DB
- Metasploit Framework

## ⚙️ Methodology

### 1. Credential Capture
Used Responder to capture NTLMv2 hashes via network poisoning.

### 2. Password Cracking
Used John the Ripper to convert hashes into plaintext passwords.

### 3. Password Auditing
Performed audit using L0phtCrack to identify weak credentials.

### 4. Vulnerability Research
Used Exploit-DB to identify known vulnerabilities.

### 5. Exploitation
Generated payload using msfvenom and gained access via Metasploit.

### 6. Post Exploitation
Established Meterpreter session and monitored system via VNC.

## 📊 Outcome
- Successfully captured credentials
- Cracked weak passwords
- Gained remote system access
- Demonstrated attacker workflow

## ⚠️ Disclaimer
This project is for educational purposes only and conducted in a controlled lab environment.
