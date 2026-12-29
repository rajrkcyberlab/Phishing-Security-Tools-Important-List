
# 🔥 NUCLEI – Vulnerability Scanner

## 📌 About Nuclei

Nuclei is an open-source vulnerability scanner developed by ProjectDiscovery.

It uses customizable templates to detect security issues in authorized targets.

## 🎯 Main Features

- Vulnerability Detection
- Web Application Security Testing
- API Security Testing
- Network Scanning
- Misconfiguration Detection
- Custom Security Templates
- Automated Security Checks

## 💻 Official Installation

Official documentation:
https://docs.projectdiscovery.io/tools/nuclei/install

### Kali Linux Installation

```bash
sudo apt update
sudo apt install nuclei -y
```

Check version:

```bash
nuclei -version
```

Update Nuclei templates:

```bash
nuclei -update-templates
```

## 🪟 Windows Installation

Download the official Windows release:

https://github.com/projectdiscovery/nuclei/releases

Extract the downloaded archive and run Nuclei from PowerShell.

## 🚀 Basic Commands

### 1. Check Version

```bash
nuclei -version
```

### 2. Display Help

```bash
nuclei -h
```

### 3. Scan Your Authorized Lab

```bash
nuclei -u https://your-lab.example
```

Replace the example with your own authorized lab URL.

### 4. Scan Using Specific Templates

```bash
nuclei -u https://your-lab.example -t http/
```

### 5. Save Scan Results

```bash
nuclei -u https://your-lab.example -o results.txt
```

## 📊 Common Use Cases

1. Web vulnerability assessment
2. API security testing
3. Security misconfiguration checks
4. Vulnerability verification
5. Authorized penetration testing

## ⚠️ Important Safety Rules

- Scan only systems you own or have permission to test.
- Use safe templates in production environments.
- Avoid aggressive scans without approval.
- Review findings manually before reporting.
- Never expose private scan reports or credentials.

## 🔗 Official Resources

GitHub:
https://github.com/projectdiscovery/nuclei

Documentation:
https://docs.projectdiscovery.io/tools/nuclei/overview

ProjectDiscovery:
https://projectdiscovery.io/

## 👨‍💻 RK CYBER LAB

Cybersecurity | Ethical Hacking | Network Security

Learn Responsibly. Test Legally. Stay Secure.
