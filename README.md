# APV-X
# XSS Vulnerability Scanner

This is a Python-based tool that scans websites for Cross-Site Scripting (XSS) vulnerabilities. It identifies potential XSS vulnerabilities by submitting common XSS payloads to forms and analyzing responses.

> **Disclaimer:** This tool is intended for authorized security testing only. Do not use it against systems you do not own or have explicit written permission to test. Unauthorized scanning may be illegal.

## Features

- **XSS Payload Injection:** Uses a curated set of common XSS payloads to test whether input fields are vulnerable to script injection.
- **Form Scanning:** Automatically detects and enumerates forms on webpages and tests them for XSS vulnerabilities.
- **Website Crawling:** Recursively crawls internal links from a given entry point, scanning all reachable pages for XSS vulnerabilities.
- **Scan Reports:** Generates a detailed, structured report of all discovered vulnerabilities, including the payloads used and affected URLs.

## Requirements

- Python 3.x
- `requests` library
- `beautifulsoup4` library

To install the necessary dependencies, run:

```
pip install requests beautifulsoup4
```

## Usage

1. Clone this repository:

```
git clone https://github.com/yourusername/xss-scanner.git
cd xss-scanner
```

2. Run the script:

```
python xss_scanner.py
```

3. Enter the URL of the website you wish to scan when prompted.

Example:

```
Enter the URL to scan: https://example.com
```

4. The tool will crawl the website, scan for forms, submit payloads to those forms, and generate a scan report.

5. The report will be saved as `xss_scan_report.txt`.

## Example Output

```
Enter the URL to scan: https://example.com

🔍 Crawling website to find pages...
   - Found page: https://example.com/contact

🔍 Scanning https://example.com/contact (contact) for XSS vulnerabilities...

✅ XSS found: https://example.com/contact (contact) with payload: <script>alert('XSS')</script>

📄 Scan report saved as xss_scan_report.txt
```

## Report Format

The generated report contains a structured list of discovered XSS vulnerabilities, including the location (e.g., form name or URL), the payload that was successful, and the URL where the vulnerability was detected.

```
XSS Vulnerability Scan Report for https://example.com
==================================================

Vulnerability in contact: https://example.com/contact
Payload: <script>alert('XSS')</script>

...
```

## Project Structure

```
xss-scanner/
├── xss_scanner.py       # Main scanner script
├── xss_scan_report.txt  # Generated after each scan run
└── README.md
```

## Contributing

Contributions are welcome. To get started:

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes with a descriptive message: `git commit -m "Add: description of change"`
4. Push to your branch: `git push origin feature/your-feature-name`
5. Open a Pull Request for review.

Please ensure all changes are tested and do not introduce regressions.

## License

This project is licensed under the [MIT License](LICENSE).
