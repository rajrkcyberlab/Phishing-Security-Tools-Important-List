
# 🛡️ WAZUH – SIEM & XDR Security Platform

## 📌 About Wazuh

Wazuh is an open-source security monitoring platform.

It helps organizations monitor endpoints, detect threats and investigate security events.

## 🎯 Main Features

- Security Monitoring
- Threat Detection
- Log Analysis
- File Integrity Monitoring
- Vulnerability Detection
- Intrusion Detection
- Compliance Monitoring
- Incident Response

## 💻 Official Installation

Website:
https://wazuh.com/

Installation Guide:
https://documentation.wazuh.com/current/quickstart.html

GitHub:
https://github.com/wazuh/wazuh

## 🐧 Installation Information

Wazuh provides different components:

1. Wazuh Indexer
2. Wazuh Server
3. Wazuh Dashboard
4. Wazuh Agent

For a complete installation, follow the official quickstart guide.

## 🔍 Useful Commands

### Check Wazuh Agent Status

```bash
sudo systemctl status wazuh-agent
```

### Restart Wazuh Agent

```bash
sudo systemctl restart wazuh-agent
```

### Enable Agent at Startup

```bash
sudo systemctl enable wazuh-agent
```

### Check Agent Logs

```bash
sudo journalctl -u wazuh-agent -n 50
```

## 🖥️ Dashboard

After installing and configuring the Wazuh server, open its dashboard using the HTTPS address and port configured during installation.

## 📊 Practical Uses

1. Monitor computer security.
2. Detect suspicious login activity.
3. Monitor system logs.
4. Identify file changes.
5. Investigate security alerts.
6. Monitor endpoint vulnerabilities.

## ⚠️ Security Rules

- Monitor only authorized computers.
- Protect dashboard credentials.
- Keep Wazuh updated.
- Do not share API keys or passwords.
- Review alerts before taking action.

## 🔗 Official Resources

Website:
https://wazuh.com/

Documentation:
https://documentation.wazuh.com/

GitHub:
https://github.com/wazuh/wazuh

## 👨‍💻 RK CYBER LAB

Cybersecurity | Ethical Hacking | SIEM | XDR

Learn Responsibly. Monitor Smartly. Stay Secure.
