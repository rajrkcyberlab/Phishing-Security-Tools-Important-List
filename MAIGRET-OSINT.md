
# ☠️ MAIGRET – ADVANCED OSINT TOOL

<p align="center">
  <img src="https://img.shields.io/badge/TOOL-MAIGRET-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/CATEGORY-OSINT-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/RK-CYBER%20LAB-red?style=for-the-badge">
</p>

## 📌 ABOUT MAIGRET

Maigret is an open-source OSINT tool used to search public online accounts using a username.

It checks supported websites and generates investigation reports.

## 🎯 MAIN FEATURES

- Username Investigation
- Public Profile Discovery
- Social Media Account Search
- Website Account Checking
- HTML Report Generation
- PDF Report Generation
- JSON Report Export
- CSV Report Export

## 🔗 OFFICIAL LINKS

GitHub:
https://github.com/soxoj/maigret

Documentation:
https://maigret.readthedocs.io/

## 🐉 KALI LINUX INSTALLATION

Update Kali Linux:

```bash
sudo apt update
```

Install Python and pipx:

```bash
sudo apt install python3 python3-pip pipx -y
```

Install Maigret:

```bash
pipx install maigret
```

Ensure pipx commands are available:

```bash
pipx ensurepath
```

If required, reopen your terminal.

Check installation:

```bash
maigret --help
```

## 🔍 BASIC COMMANDS

### 1. Search a Username

```bash
maigret YOUR_USERNAME
```

### 2. Generate HTML Report

```bash
maigret YOUR_USERNAME --html
```

### 3. Generate PDF Report

```bash
maigret YOUR_USERNAME --pdf
```

### 4. Generate CSV Report

```bash
maigret YOUR_USERNAME --csv
```

### 5. Search All Supported Sites

```bash
maigret YOUR_USERNAME -a
```

### 6. Open Web Interface

```bash
maigret --web 5000
```

Open browser:

http://127.0.0.1:5000

## 📊 REPORTS

Maigret can generate:

- HTML Reports
- PDF Reports
- CSV Reports
- JSON Reports
- Text Reports

## 📱 INFORMATION YOU MAY FIND

- Public username matches
- Public profile links
- Available account information
- Links between publicly visible accounts

## ⚠️ IMPORTANT LIMITATIONS

- Maigret searches by username, not phone number.
- It does not guarantee email discovery.
- It cannot reveal private messages or passwords.
- A matching username does not prove that two accounts belong to the same person.
- Results may contain false positives.

## 🔐 ETHICAL USE

- Investigate your own usernames or accounts you are authorized to assess.
- Respect privacy.
- Do not use findings to harass or target people.
- Do not publish private personal information.

## 👨‍💻 RK CYBER LAB

Cybersecurity | OSINT | Digital Investigation

LEARN RESPONSIBLY
INVESTIGATE LEGALLY
STAY SECURE
