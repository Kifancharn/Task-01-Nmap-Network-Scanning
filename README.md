# Basic Network Scanning with Nmap

## Project Overview

This project demonstrates basic network reconnaissance and port scanning using **Nmap (Network Mapper)** on a local Ubuntu 24.04.1 LTS environment running through WSL2.

The objective is to identify open TCP ports, detect running services and their versions, attempt operating system detection, and analyse potential security risks.

## Objectives

- Install and configure Nmap.
- Perform basic TCP port scanning.
- Identify open ports and associated services.
- Perform service version detection.
- Attempt operating system detection.
- Analyse potential security risks.
- Document findings and recommendations.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Nmap 7.94SVN | Network scanning and service detection |
| Ubuntu 24.04.1 LTS | Linux environment |
| WSL2 | Windows Subsystem for Linux |
| Bash Terminal | Executing scanning commands |

## Installation

Update the Ubuntu package repository:

```bash
sudo apt update
```

Install Nmap:

```bash
sudo apt install nmap -y
```

Verify installation:

```bash
nmap --version
```

## Network Scanning Methodology

The assessment was performed against the local loopback address:

`127.0.0.1`

### 1. Basic Port Scanning

Command:

```bash
nmap 127.0.0.1
```

Purpose:

Identifies commonly scanned TCP ports and determines whether they are open or closed.

### 2. Service Version Detection

Command:

```bash
nmap -sV 127.0.0.1
```

Purpose:

Identifies services running on open ports and attempts to determine their versions.

### 3. Operating System Detection

Command:

```bash
nmap -O 127.0.0.1
```

Purpose:

Uses TCP/IP fingerprinting to attempt to identify the target operating system.

## Scan Results

The assessment identified two open TCP ports.

| Port | Protocol | Service | Detected Version |
|---|---|---|---|
| 111 | TCP | rpcbind | 2–4 |
| 2049 | TCP | NFS | 3–4 |

The basic scan also reported 998 closed TCP ports.

### Port 111 – RPCbind

**Description:** RPCbind helps clients discover Remote Procedure Call (RPC) services available on a system.

**Potential Security Risk:** Exposing RPC services unnecessarily can reveal information about services running on the system.

**Recommended Mitigation:**
- Restrict access to trusted systems.
- Disable unnecessary RPC services.
- Review service exposure and firewall rules.

### Port 2049 – Network File System (NFS)

**Description:** NFS allows systems to access files over a network.

**Potential Security Risk:** Incorrectly configured NFS exports and permissions may expose sensitive files to unauthorised users.

**Recommended Mitigation:**
- Restrict NFS exports to authorised clients.
- Apply appropriate file permissions.
- Limit network access to trusted systems.

## Operating System Detection Findings

The OS detection scan completed, but Nmap did not identify an exact operating system match.

Nmap generated a TCP/IP fingerprint, but the result was inconclusive.

The target environment was Ubuntu 24.04.1 LTS running through WSL2. Virtualised networking can affect OS fingerprinting results.

## Security Observations

1. Two open TCP ports were identified: 111 and 2049.
2. RPCbind and NFS services should be reviewed to confirm whether they are required.
3. Access to network file-sharing services should be restricted.
4. OS fingerprinting did not produce an exact match.
5. Further configuration reviews would be required to determine actual vulnerabilities.

## Screenshots

Screenshots of the following scans will be maintained in the `screenshots/` directory:

- Basic Nmap scan.
- Service version detection.
- Operating system detection.

## Conclusion

This project demonstrated how Nmap can be used to identify open ports, detect network services, and gather operating system information.

The scan identified RPCbind on port 111 and NFS on port 2049. These findings demonstrate the importance of reviewing exposed services, restricting unnecessary network access, and applying secure configurations.

Nmap is a useful tool for network administrators and cybersecurity professionals during authorised network assessments.

## Ethical Considerations

All scanning activities in this project were performed against the local machine using the loopback address `127.0.0.1`.

Network scanning must only be performed on systems owned by the tester or where explicit authorisation has been granted.

Never scan external or production systems without permission.

