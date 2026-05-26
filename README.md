# APV-X
XSS Vulnerability Scanner
A lightweight, Python-based security tool for detecting Cross-Site Scripting (XSS) vulnerabilities in web applications. It crawls target websites, identifies input forms, injects common XSS payloads, and produces a structured vulnerability report.

Disclaimer: This tool is intended for authorized security testing only. Do not use it against systems you do not own or have explicit permission to test. Unauthorized scanning may be illegal.


Features

Automated Form Discovery — Detects and enumerates all HTML forms across crawled pages.
XSS Payload Injection — Submits a curated set of common XSS payloads to discovered input fields.
Website Crawling — Recursively traverses internal links from a given entry point to maximize coverage.
Vulnerability Reporting — Generates a structured plaintext report listing all detected vulnerabilities, associated payloads, and affected URLs.


Requirements

Python 3.x
requests
beautifulsoup4


Installation
1. Clone the repository:
bashgit clone https://github.com/yourusername/xss-scanner.git
cd xss-scanner
2. Install dependencies:
bashpip install requests beautifulsoup4

Usage
Run the scanner:
bashpython xss_scanner.py
Enter the target URL when prompted:
Enter the URL to scan: https://example.com
The tool will crawl the site, test all discovered forms, and save a report upon completion.

Example Output
Enter the URL to scan: https://example.com

🔍 Crawling website to find pages...
   - Found page: https://example.com/contact

🔍 Scanning https://example.com/contact for XSS vulnerabilities...

✅ Vulnerability detected: https://example.com/contact
   Form:    contact
   Payload: <script>alert('XSS')</script>

📄 Scan report saved as xss_scan_report.txt

Report Format
The generated report (xss_scan_report.txt) documents each confirmed vulnerability with the following structure:
XSS Vulnerability Scan Report
Target: https://example.com
Generated: 2025-01-01 12:00:00
==================================================

[VULNERABILITY #1]
URL:     https://example.com/contact
Form:    contact
Payload: <script>alert('XSS')</script>

--------------------------------------------------
Total vulnerabilities found: 1

Project Structure
xss-scanner/
├── xss_scanner.py       # Main scanner script
├── xss_scan_report.txt  # Generated after each scan run
└── README.md

Contributing
Contributions are welcome. To get started:

Fork the repository.
Create a feature branch: git checkout -b feature/your-feature-name
Commit your changes: git commit -m "Add: description of change"
Push to your branch: git push origin feature/your-feature-name
Open a Pull Request.

Please ensure all changes are tested and do not introduce regressions.

License
This project is licensed under the MIT License.
