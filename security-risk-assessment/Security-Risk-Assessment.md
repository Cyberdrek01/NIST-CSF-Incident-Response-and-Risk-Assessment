# Security Risk Assessment Report

## Part 1: Selected Network Hardening Tools & Methods

| Security Hardening Task | Vulnerability Addressed |
| :--- | :--- |
| **1. Password Policies** | Addresses **Vulnerability #1** (employees sharing passwords) and **Vulnerability #2** (database administrator password left set to default). |
| **2. Multifactor Authentication (MFA)** | Addresses **Vulnerability #4** (MFA is not used) and provides defense-in-depth protection against **Vulnerabilities #1 and #2**. |
| **3. Firewall Maintenance (alongside Port Filtering)** | Addresses **Vulnerability #3** (firewalls having no rules in place to filter inbound and outbound network traffic). |

---

## Part 2: Hardening Recommendations & Rationale

### 1. Password Policies
Password policies prevent attackers from easily guessing user credentials either manually or via automated scripts attempting thousands of leaked credentials (brute-force and credential-stuffing attacks). Following the latest NIST password guidelines, the organization should eliminate shared and default credentials and focus on cryptographic salting and hashing for stored passwords, rather than relying solely on overly complex character rules or forced frequent password rotations.

### 2. Multifactor Authentication (MFA)
MFA requires users to verify their identity using two or more independent authentication factors (such as a password combined with a one-time password [OTP], authenticator app, hardware security key, or biometric) before accessing internal systems or networks. Even if an employee's password is guessed, phished, or compromised in a brute-force attack, an unauthorized actor still cannot access the internal network or customer database without the second authentication factor.

### 3. Firewall Maintenance (alongside Port Filtering)
Because the organization's firewalls currently lack rules filtering inbound or outbound traffic, internal servers and databases remain exposed to unauthorized external connections and unchecked data exfiltration. Regular firewall maintenance paired with strict port filtering establishes explicit allow/deny rules that block unauthorized traffic, close unnecessary ports, and restrict communication solely to approved services and IP ranges—preventing attackers from probing open ports, infiltrating the internal network, or exfiltrating customer records.
