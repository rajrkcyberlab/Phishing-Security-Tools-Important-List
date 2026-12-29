
# 🔍 NESSUS – Vulnerability Scanner

## 📌 About Nessus

Nessus is a vulnerability assessment tool developed by Tenable.

It helps security professionals identify:
- Security vulnerabilities
- Missing software updates
- Weak configurations
- Network security issues
- Potential system risks

## 🎯 Main Features

1. Vulnerability Scanning
2. Network Security Assessment
3. Configuration Auditing
4. Risk Identification
5. Security Reports
6. Vulnerability Prioritization

## 💻 Official Download

Website:
https://www.tenable.com/products/nessus

Documentation:
https://docs.tenable.com/nessus/

## 🐉 Kali Linux Installation

Download the appropriate Nessus package from the official website.

After downloading the Debian package, open Terminal:

```bash
cd ~/Downloads
```

Install the downloaded package:

```bash
sudo dpkg -i Nessus-*.deb
```

If dependencies are missing:

```bash
sudo apt --fix-broken install
```

Start Nessus:

```bash
sudo systemctl start nessusd
```

Enable automatic startup:

```bash
sudo systemctl enable nessusd
```

Check service status:

```bash
sudo systemctl status nessusd
```

## 🌐 Open Nessus Dashboard

Open your browser:

```text
https://localhost:8834
```

Follow the official setup instructions and activate your available Nessus edition.

## 🔎 Basic Security Workflow

1. Open Nessus Dashboard.
2. Create a new scan.
3. Select an appropriate scan template.
4. Enter an IP address or hostname you own or are authorized to test.
5. Configure scan settings.
6. Launch the scan.
7. Review identified vulnerabilities.
8. Export the security report.

## 📊 Important Scan Information

- Critical
- High
- Medium
- Low
- Informational

## ⚠️ Security Warning

Only scan your own devices, lab environments or systems for which you have explicit permission.

Do not scan public networks or third-party websites without authorization.

## 🔗 Useful Resources

Official Website:
https://www.tenable.com/products/nessus

Official Documentation:
https://docs.tenable.com/nessus/

## 👨‍💻 RK CYBER LAB

Cybersecurity | Ethical Hacking | Network Security

Learn responsibly. Test legally. Stay secure.
