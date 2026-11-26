# Incident Report Analysis (NIST CSF)

## Executive Summary
Our multimedia organization experienced a two-hour Denial-of-Service (DoS) attack compromising the internal network. During the attack, the organization's network services stopped responding due to an incoming flood of ICMP packets. The incident management team responded by blocking incoming ICMP packets at the perimeter, taking all non-critical network services offline, and restoring critical network services. Following the event, the network security team hardened the environment by implementing ICMP rate limiting, source IP address verification, network monitoring software, and an Intrusion Detection and Prevention System (IDS/IPS).

---

## NIST Cybersecurity Framework (CSF) Breakdown

### 1. Identify
* **Attack Type and Root Cause:** A volumetric Denial-of-Service (DoS) attack—specifically an ICMP flood—exploited an unconfigured perimeter firewall, allowing the attacker to overwhelm the company's network.
* **Affected Systems and Assets:** The perimeter firewall, internal network infrastructure, and internal servers hosting web design services, graphic design tools, and social media marketing solutions. Normal internal network operations were completely disrupted for two hours.
* **Risk Management Strategy:** Establish regular security audits of firewall configurations, network devices, systems, and access privileges to uncover misconfigurations before attackers can exploit them.

### 2. Protect
* **Perimeter Rate Limiting:** Implemented a new firewall rule to limit the rate of incoming ICMP packets.
* **Anti-Spoofing Controls:** Enabled source IP address verification on the firewall to check for spoofed IP addresses on incoming ICMP packets.
* **Traffic Visibility & Prevention:** Deployed network monitoring software to detect abnormal traffic patterns and an IDS/IPS system to filter out malicious ICMP traffic based on suspicious characteristics.

### 3. Detect
* **Network Monitoring System:** Implemented continuous network traffic monitoring to establish a normal traffic baseline and trigger automated real-time alerts when abnormal spikes occur.
* **Intrusion Detection:** Deployed an Intrusion Detection System (IDS) to inspect packet characteristics and flag potential DoS signatures early, reducing the time required to recognize an active attack.

### 4. Respond
* **Containment:** If a similar DoS/ICMP flood occurs, immediately block all incoming ICMP packets at the perimeter and take non-critical network services offline to relieve congestion and preserve bandwidth.
* **Investigation & Analysis:** Analyzed network logs and traffic flows to confirm the root cause (an ICMP flood exploiting an unconfigured firewall).
* **Process Improvement:** Used post-incident findings to update firewall rule sets and strengthen the network defense architecture against repeat attacks.

### 5. Recover
* **Service Restoration:** Restored critical network services first once the ICMP flood was blocked, followed by safely bringing non-critical internal services back online.
* **Verification:** Monitored network performance and traffic stability to confirm normal internal operations were fully restored after the two-hour outage.

---

## Reflections & Key Takeaways
This incident demonstrates how a single misconfigured security control (an unconfigured firewall) can bring down an entire network infrastructure. Combining preventive perimeter controls with real-time visibility ensures defense-in-depth, allowing the security team to detect and block volumetric attacks before they cause prolonged downtime.
