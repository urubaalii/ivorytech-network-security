# IvoryTech Solutions | Enterprise Network Security

## Project Overview

IvoryTech Solutions is an enterprise cybersecurity case study
developed as a final project for Information Security Engineering
and Administration at New York Institute of Technology.

The project explores the design and protection of a simulated
technology consulting company with approximately 35 employees
across multiple departments.

## Technologies & Tools

- Cisco Packet Tracer
- Wireshark
- Nmap
- RSA Public-Key Cryptography
- Network Firewalls
- File Access Control

## Project Objectives

- Design an enterprise network architecture.
- Analyze insecure network communication protocols.
- Identify exposed network ports and services.
- Explore departmental access control permissions.
- Develop organizational cybersecurity policies.
- Demonstrate public-key encryption.

## Network Architecture

Designed a conceptual enterprise network incorporating:

- Desktop workstations and laptops
- File and web servers
- Network switches and router
- Firewall appliance
- Wireless access point
- Network printing resources

## Security Analysis

### Wireshark Packet Analysis

Examined Telnet network traffic to demonstrate the risks
associated with unencrypted communication.

Identified SSH as a more secure alternative for remote access.

### Nmap Port Scanning

Performed a local system port scan to identify exposed TCP
ports and evaluate potential security risks associated with
active network services.

### Access Control

Documented a departmental permission model based on
the principle of least privilege.

| Department | Permission |
|------------|------------|
| IT | Full Control |
| Management | Modify |
| Employees | Read Only |

### Security Policy Development

Developed a malware and phishing prevention policy covering:

- Suspicious email identification
- Unauthorized software prevention
- Antivirus protection
- Security patching
- Multi-factor authentication
- Security incident reporting

### RSA Encryption

Demonstrated public-key encryption and decryption using
a simulated confidential payroll document.

## Future Improvements

- Implement network segmentation using VLANs.
- Configure and test firewall access control rules.
- Integrate centralized security monitoring.
- Develop an incident response framework.
- Validate network connectivity and security controls.

## Skills Demonstrated

Network Security | Packet Analysis | Service Enumeration |
Access Control | Cryptography | Security Policy Development

## Disclaimer

This project was developed for academic and educational purposes.
Security testing was conducted in a local educational environment.
The company and its infrastructure are simulated.

## Screenshots & Project Documentation

### 1. Enterprise Network Architecture

Conceptual enterprise network designed using Cisco Packet Tracer, illustrating the placement of workstations, servers, routers, switches, firewalls, and wireless access points.

[View Network Topology](screenshots/network-topology.pdf)

### 2. Wireshark Packet Analysis

Analysis of Telnet network traffic to demonstrate the security risks associated with plaintext communication and the importance of encrypted alternatives such as SSH.

[View Wireshark Analysis](screenshots/wireshark-analysis%20.pdf)

### 3. Nmap Port Scanning

Local port scan conducted to identify open TCP ports and associated service labels, providing insight into potential system exposure.

[View Nmap Scan Results](screenshots/nmap-results.pdf)

### 4. Departmental Access Control

Permission model demonstrating the principle of least privilege through departmental access restrictions and different levels of authorization.

[View Access Control Permissions](screenshots/access-control.pdf)

### 5. Malware & Phishing Prevention Policy

Organizational security policy outlining preventative measures, employee responsibilities, authentication practices, and security incident reporting procedures.

[View Security Policy](screenshots/security-policy.pdf)

### 6. RSA Encryption & Decryption

Demonstration of asymmetric cryptography using a simulated confidential payroll document to illustrate the role of public and private keys in protecting sensitive information.

[View RSA Encryption Demonstration](screenshots/rsa-encryption.pdf)

## Key Findings

- Unencrypted communication protocols introduce confidentiality risks.
- Open ports and active services require regular security assessment.
- Role-based access restrictions help reduce unauthorized access.
- Organizational security policies complement technical security controls.
- Asymmetric encryption supports the protection of sensitive information.

## Lessons Learned

This project strengthened my understanding of enterprise cybersecurity and demonstrated the importance of combining network security, access management, cryptography, and organizational policies to establish a layered approach to cyber defense.

## Academic Information

- **University:** New York Institute of Technology
- **Course:** Information Security Engineering & Administration
- **Semester:** Spring 2026
- **Author:** Uruba Ali
- **Project Type:** Undergraduate Final Project
