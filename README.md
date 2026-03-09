# The WiFi Breadcrumb

**How a guest WiFi credential in a stealer log exposed a supply chain compromise.**

---

A threat intelligence methodology case study demonstrating how captive portal credentials found in underground stealer log databases can prove physical presence, identify vendor relationships, and unravel supply chain compromises that would otherwise go completely undetected.

## Read the full write-up

**https://pst8055.github.io/wifi-breadcrumb/**

## What's this about?

During a routine credential exposure assessment, a guest WiFi captive portal URL appeared in a stealer log database. That single anomaly led to uncovering:

- A vendor consultant's laptop infected with credential-stealing malware for years
- Cloud admin credentials for the target organization stolen from that laptop
- 20+ other client organizations compromised through the same vendor
- The vendor itself separately breached (CRM database leaked on dark web)

This write-up walks through the six-step methodology — from initial anomaly detection to full supply chain attribution — without disclosing any real credentials, names, or identifying information.

## Who is this for?

- **CTI analysts** looking for new pivot techniques in stealer log data
- **Blue teams / CISOs** wanting to understand supply chain risk from vendor access
- **Security researchers** interested in physical-to-digital attribution methods

## No sensitive data

This is a methodology case study only. All company names, credentials, hostnames, and IP addresses are anonymized. No PII or real intelligence is disclosed.

## License

MIT
