# cybersecurity-firewall-task4
Advanced firewall configuration on Windows 10 using Windows Defender Firewall. Includes creating TCP port block/allow rules, Telnet testing, IP-based exceptions, logging dropped packets, and rule management via GUI &amp; CLI. Part of cybersecurity training for network traffic filtering


# 🔥 Cybersecurity Firewall Task 4 – Advanced Windows Firewall Configuration (GUI Method)

## 📌 Overview
This project demonstrates **basic and advanced firewall management** on **Windows 10** using **Windows Defender Firewall with Advanced Security** (GUI method).  
The task involves creating inbound TCP block rules, testing them using Telnet, and removing the rules to restore the original state.  
This work was completed as part of the **Cybersecurity Internship – Task 4**.

---

## 🛠 Tools Used
- **Windows 10**
- **Windows Defender Firewall with Advanced Security** (GUI)
- **Telnet Client** (Windows Feature)
- **Command Prompt**
- **Screenshot Tool** (Snipping Tool / Snip & Sketch)

---

## ⚙ Steps Performed

### 1️⃣ Preparation
- Enabled **Telnet Client** from *Windows Features* to allow Telnet connection testing.
- Opened **Windows Defender Firewall with Advanced Security**:
  - Press **Windows + R** → type `wf.msc` → press **Enter**.
- Reviewed **Inbound Rules** to see existing firewall configurations.

---

### 2️⃣ Blocking TCP Port 23 (Telnet) – GUI Method
1. In **Inbound Rules**, clicked **New Rule**.
2. Selected **Port** → clicked **Next**.
3. Chose **TCP** and entered **Specific local ports: 23** → clicked **Next**.
4. Selected **Block the connection** → clicked **Next**.
5. Applied the rule to **Domain**, **Private**, and **Public** → clicked **Next**.
6. Named the rule **Block Telnet Port 23** → clicked **Finish**.

---

### 3️⃣ Testing the Block
- Opened Command Prompt and ran:
```cmd``
telnet localhost 23```

4️⃣ Removing the Rule
Went back to Inbound Rules.

Located Block Telnet Port 23.

Right-clicked the rule and selected Delete to restore normal network access.

<img width="1482" height="762" alt="result1" src="https://github.com/user-attachments/assets/da165dae-4b3a-4cf3-af1b-33e7118483fe" />
<img width="1920" height="1020" alt="firewall2" src="https://github.com/user-attachments/assets/a69bca22-d75d-4a45-904a-051be39378e7" />
<img width="682" height="392" alt="firewall" src="https://github.com/user-attachments/assets/35044495-6335-48ef-bab2-3a868b3e3875" />
<img width="892" height="731" alt="blocktelnetport" src="https://github.com/user-attachments/assets/f5976eef-6578-45f8-a95d-71dd483cba95" />
<img width="892" height="731" alt="block telnet port2" src="https://github.com/user-attachments/assets/1ec054c2-10c0-451e-a198-f81c2e25b030" />
<img width="892" height="731" alt="block ports" src="https://github.com/user-attachments/assets/58cb9741-175a-4b5e-b507-f7b6fbc77469" />


Configured Windows Defender Firewall (GUI method) to block TCP port 23 (Telnet), tested the block using Telnet client, and removed the rule to restore access. Demonstrated practical firewall management, rule creation, testing, and deletion as part of Cybersecurity Internship – Task 4.


