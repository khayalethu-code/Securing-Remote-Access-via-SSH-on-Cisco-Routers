# Securing-Remote-Access-via-SSH-on-Cisco-Routers

This report details the implementation and verification of Secure Shell (SSH) on Cisco networking hardware to ensure secure remote management.



## **Lab Report: Securing Remote Access via SSH on Cisco Routers**

### **1. Executive Summary**

The objective of this lab is to configure and verify SSH on a Cisco 1941 router within a simulated environment. SSH provides a secure, encrypted alternative to Telnet for remote device management, mitigating the risk of credential theft via packet sniffing.

### **2. Topology**

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/cb9eb011-57cc-48dd-bee9-9218e612351f" />
 
 ## ** Lab Environment 
 
* **Tools:** Cisco Packet Tracer
* **Hardware:** Two Cisco 1941 Routers (R0 and R1)
* **Connectivity:** Routers connected via a copper crossover cable on GigabitEthernet 0/0 interfaces[cite: 41, 46].
* **Addressing Scheme:** $192.168.1.0/24$ network

### **3. Implementation Walkthrough**

#### **Task 1: Basic Device Initialization**

1.  **Hostname Configuration:**

* Assigned unique identifiers to both devices (R0 and R1) to meet the prerequisite for RSA key generation
R0
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/4fe62762-7332-4758-ab9c-fc87b8910e29" />

R1

<img width="975" height="242" alt="image" src="https://github.com/user-attachments/assets/90f4ce6c-4cfc-44c0-ac48-1e7cc3be853f" />

     
3.  **Interface Configuration:**
   
  * **R0:** $192.168.1.1/24$.
    
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/106402be-c92f-4ce3-bff7-518749df0f0d" />
<img width="975" height="106" alt="image" src="https://github.com/user-attachments/assets/351a071d-dc46-4c09-b909-43cf982e8e84" />

* **R1:** $192.168.1.2/24$
  
  * Applied the `no shutdown` command to bring the interfaces to an "up" state.
      <img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/83c9ed0b-b97f-4c9e-8b08-053243dbcbdd" />

5**Connectivity Testing:** A successful ICMP ping from R0 to R1 confirmed Layer 3 connectivity.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/306aaf8f-9ccb-4b2b-b633-1b10a00de311" />


#### **Task 2: SSH Security Configuration**

To transition from insecure management to SSH, the following steps were executed on R1:
* **Domain Name:** Set to `labpractice.net`.
* **Cryptographic Keys:** Generated RSA keys with a modulus of **1024 bits** to support SSH version 1.99/2[cite: 54].
* **SSH Parameters:**
    * **Timeout:** Configured for 60 seconds of inactivity.
    * **Authentication Retries:** Set to 2 attempts.
* **Line Access:** Restricted Virtual Type Terminal (VTY) lines to SSH only using `transport input ssh` and set the access password.
  
  <img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/e01dc78f-d157-4679-855c-5f32cdec34b8" />


### **4. Verification & Testing**

* **Negative Testing (Telnet):** Attempting to connect via Telnet resulted in a failed connection, confirming that insecure protocols are blocked.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/e1d37627-28c5-4601-a15c-905b59041385" />

  
* **Authentication Hardening:** Tested the retry limit by entering the incorrect password twice, resulting in the connection being closed by the foreign host.

  <img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/d754f543-de98-47e5-b74f-923233c3736c" />

* **Success Criteria:** Successfully established an encrypted session from R0 to R1 using the correct credentials

  <img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/0ae91a96-c72c-4588-bdbd-c664bf567fda" />




## **Skills & Organizational Benefits**

### **Skills Demonstrated**

* **Network Security:** Implementing encrypted management protocols and hardening VTY lines.
* **Cisco IOS Proficiency:** Command-line interface (CLI) navigation and advanced configuration.
* **Troubleshooting:** Verifying connectivity and protocol restrictions through methodical testing.
* **Cryptography:** Configuring RSA key pairs for secure data transmission.

### **Benefits to Organizations**

* **Data Integrity & Confidentiality:** SSH encrypts all traffic, including passwords, preventing unauthorized actors from capturing sensitive administrative data.
* **Regulatory Compliance:** Meets industry standards (such as PCI-DSS or HIPAA) that require encrypted access for systems managing sensitive data.
* **Reduced Attack Surface:** By disabling Telnet and limiting authentication retries, the organization is better protected against brute-force and man-in-the-middle (MITM) attacks.
