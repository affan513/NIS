# Study and Demonstration of Nmap

## Project Overview
This project is an academic study and practical demonstration of **Nmap (Network Mapper)**, a widely used open-source tool for network discovery and security auditing.

This project was performed using **Windows Command Prompt (CMD)** and focuses on demonstrating safe and authorized use of Nmap for educational purposes.

---

## Objective
The objective of this project is to understand and demonstrate key functionalities of Nmap through practical command-line execution.

---

## Tool Used
- **Tool Name:** Nmap
- **Version Used:** Nmap 7.99
- **Platform:** Windows CMD

---

## Safe Targets Used
To ensure ethical and authorized usage, the following targets were used:

- **scanme.nmap.org** (official Nmap public test host)
- **45.33.32.156** (direct IP of scanme.nmap.org)
- **127.0.0.1** (localhost)

---

## Final 6 Functionalities Demonstrated

### 1. Host Discovery and Fast Port Scanning
```bash
nmap -F 45.33.32.156
```

### 2. Service Version Detection
```bash
nmap -sV -p 22,80 45.33.32.156
```

### 3. NSE Script Demonstration (Banner Script)
```bash
nmap --script banner -p 22,80 45.33.32.156
```

### 4. Advanced Scan Technique (TCP SYN Scan)
```bash
nmap -sS -p 22,80 45.33.32.156
```

### 5. Security-Oriented NSE Check on Localhost
```bash
nmap -Pn -p 445 --script smb-security-mode 127.0.0.1
```

### 6. Network Mapping and Traceroute
```bash
nmap -sn --traceroute 45.33.32.156
```

---

## Short Description of Each Functionality

- **Fast Scan (`-F`)**: Quickly scans the most common ports on the target.
- **Service Version Detection (`-sV`)**: Identifies running services and their versions.
- **NSE Banner Script**: Demonstrates Nmap Scripting Engine (NSE) by retrieving service banners.
- **SYN Scan (`-sS`)**: Performs a fast and advanced TCP SYN scan.
- **SMB Security Script**: Demonstrates a security-oriented script on an authorized local target.
- **Traceroute (`--traceroute`)**: Displays the network path from source to destination.

---

## Ethical Note
This project was conducted strictly for academic and educational purposes.

- Public scans were performed only on the **official Nmap test host**
- Security-related script testing was performed only on **localhost**
- No unauthorized or intrusive scanning was performed

---

## Official Tool Source
Nmap is an open-source tool. Official repository:

- https://github.com/nmap/nmap

