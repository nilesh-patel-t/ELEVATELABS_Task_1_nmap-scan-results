# ELEVATELABS_Task_1_nmap-scan-results
submission for elevate labs cyber security internship task - 1
# Elevate Labs - Task 1: Local Network Port Scan

## 1. Task Objective

The goal was to scan my local network using **Nmap** to find all devices and check which ports they have open. This helps us understand the network's exposure and potential security weaknesses.

## 2. Scan Details & Results

| Component | Detail |
| :--- | :--- |
| **Tool Used** | Nmap (Network Mapper) |
| **Command** | `nmap -sS 192.168.0.108/24 -oN nmap_scan-results.txt` |
| **Method** | TCP SYN Scan (`-sS`) |
| **Outcome** | 4 active hosts with open ports were found on the network. |

**Open Ports Found:**

| IP Address | Open Port(s) | Associated Service |
| :--- | :--- | :--- |
| **192.168.0.1** | 22, 53, 80, 1900 | SSH, DNS, HTTP, UPNP |
| **192.168.0.104** | 7070 | realserver (Streaming) |
| **192.168.0.107** | 80, 8009, 8443 | HTTP, AJP13, HTTPS-ALT |
| **192.168.0.106** | 7678 | realserver (Streaming) |

## 3. Security Analysis (Risks)

The open ports increase the risk of an attack. The biggest issues found are:

* **Port 22 (SSH):** Highly exposed to automated **Brute-Force Attacks** if it uses simple passwords. If an attacker guesses the password, they get remote control.
* **Port 80 (HTTP):** Exposes all web traffic as **unencrypted plaintext**, which can be easily intercepted. It also makes the host vulnerable to common web attacks (like SQLi).
* **Port 1900 (UPNP):** This is often a router or modem service. UPNP is known for security flaws because it lets devices automatically open other ports, potentially exposing the entire network.
* **Ports 7070/7678/8009:** These are often used by specific applications (like streaming or Tomcat web servers). The risk here is that the software running on them could be **outdated or unpatched**, giving hackers an easy entry point.

## 4. Recommendations to Secure the Network

The best defense is to reduce the attack surface.

1.  **Close Unnecessary Ports:** Shut down **any** service that is not absolutely required on the network, especially 7070 and 7678.
2.  **Secure SSH (Port 22):** **Disable password logins** and only use **key-based authentication**, which is much harder to crack.
3.  **Disable UPNP (Port 1900):** Turn off Universal Plug and Play on the router to prevent malicious port forwarding.
4.  **Enforce HTTPS:** Ensure all web services redirect traffic from Port 80 (HTTP) to Port 443 or 8443 (HTTPS) to keep data encrypted.
5.  **Patch Everything:** Keep all network service software (like web servers) up-to-date to fix known security vulnerabilities.
