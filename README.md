# FSAM Testing — Fingerprinting & Security Validation

Security and fingerprinting validation testing for FSAM (Firmware Security and Access Management) across versions **FSAM3**, **FSAM4**, **3.15.63**, and fingerprinting-focused test campaigns.

---

## Overview

FSAM testing validates the security posture of home networking devices — specifically how devices are identified (fingerprinted), how access is managed, and how firmware-level security policies are enforced.

---

## Test Campaigns

| Version | Focus | Directory |
|---------|-------|-----------|
| **FSAM3** | Core security baseline | `FSAM3/` |
| **FSAM4** | Enhanced policy enforcement | `FSAM4/` |
| **3.15.63** | Specific firmware build validation | `3.15.63/` |
| **FSAM Fingerprinting** | Device identification accuracy | `FSAM Fingerprinting/` |

---

## Fingerprinting Validation

Device fingerprinting determines how accurately the system identifies connected devices by:

- MAC address OUI lookup
- DHCP option fingerprinting (Option 55, 60, 61)
- mDNS / Bonjour service advertisement
- HTTP User-Agent strings
- Operating system detection via TCP/IP stack behavior

### Test Scenarios

```
1. Known device (iPhone, Android, Windows PC, Smart TV)
   → Verify correct device type classification

2. Unknown/spoofed MAC
   → Verify fallback classification behavior

3. New device class (IoT sensor, smart home hub)
   → Validate fingerprint database coverage

4. MAC randomization (iOS 14+, Android 10+)
   → Test handling of randomized MACs
```

---

## Security Validation Tests

| Test | Description | Pass Criteria |
|------|-------------|---------------|
| Unauthorized access attempt | Try admin panel with default credentials | Blocked after N attempts |
| Firmware signature verification | Flash unsigned firmware | Rejected by secure boot |
| Remote code execution (RCE) | Inject commands via web interface | Input sanitized, no execution |
| CSRF protection | Cross-site request forgery against admin UI | CSRF token required |
| SSID isolation | Client A cannot reach Client B on guest SSID | Traffic blocked at AP |
| WPA3 enforcement | Connect with WPA2-only client | Negotiation behavior correct |
| Telnet/SSH lockdown | Attempt unauthenticated shell access | Service disabled or key-only |

---

## Access Management Testing

- **Role-based access control (RBAC)** — admin vs. user vs. guest permissions
- **Session timeout** — idle session expiry validation
- **Brute-force protection** — lockout after failed login attempts
- **Certificate validation** — HTTPS admin interface TLS config

---

## Reporting

Results documented per build version with:
- Test case ID and description
- Pass / Fail / Blocked status
- Defect reference (Jira ticket)
- Screenshot evidence
- Firmware build number and date

---

## Tools

```
Wireshark       — traffic capture for fingerprint analysis
Nmap            — OS detection and port scanning (authorized)
Burp Suite      — web interface security testing (authorized)
Python          — fingerprint data parsing and report generation
Jira            — defect tracking
```
