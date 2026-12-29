
# URLSCAN API

## Introduction
URLScan API allows developers and security
researchers to integrate website scanning
and investigation into their applications.

## Official Website
https://urlscan.io/

## API Documentation
https://urlscan.io/docs/api/

## Main Features
- URL scanning API
- Scan result retrieval
- Domain investigation
- IP information
- Website screenshots
- Automated security analysis

## Python Example
Install the requests library:

pip install requests

Example: Search public URLScan results.

```python
import requests

url = "https://urlscan.io/api/v1/search/"
params = {"q": "domain:example.com"}

response = requests.get(url, params=params, timeout=20)
response.raise_for_status()

for result in response.json().get("results", []):
    print(result.get("page", {}).get("url"))
```

## How to Use
1. Visit the official URLScan website.
2. Read the API documentation.
3. Create an account if required.
4. Review API usage limits.
5. Use public search results for research.
6. Protect any API keys you use.

## Security Uses
- Phishing investigation
- Domain reputation research
- Security automation
- Threat intelligence
- SOC analyst training

## Important Safety
Do not submit private URLs or links containing
password-reset tokens to public scanning services.

Only investigate systems and domains
you are authorized to assess.

## Author
RK CYBER LAB

## Repository
RK-CYBER-SECURITY
