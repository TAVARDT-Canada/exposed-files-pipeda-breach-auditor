<p align="center">
  <a href="https://ag.tavardt.com/ca/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Exposed Files & PIPEDA & Law 25 Auditor

[![CI](https://github.com/TAVARDT-Canada/exposed-files-pipeda-breach-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-Canada/exposed-files-pipeda-breach-auditor/actions/workflows/ci.yml)
[![TAVARDT Web Diagnostics](https://img.shields.io/badge/TAVARDT-Web%20Diagnostics-1e00ff.svg)](https://tools.tavardt.com/ca/exposed-files-scanner/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

PIPEDA Division 1.1 (Breaches of Security Safeguards reporting to the OPC) and Québec Law 25 confidentiality incident prevention.

***

## 1. Critical Routes & Soft-404 False-Positive Filtering

Unlike naive scanners that only check HTTP 200, this auditor validates content signatures (`.env`, `.git/HEAD`, `.sql`, `.json`, `.aws/credentials`) and discards HTML soft-404 pages.

***

## 2. Quick Start (Zero-Dependency CLI)

```bash
python scanner.py https://your-site.ca
python scanner.py https://your-site.ca --markdown --strict
```

```text
============================================================================
  TAVARDT: Exposed Files & PIPEDA & Law 25 Auditor
============================================================================
  Target: https://your-site.ca
  Score:  [####################] 100/100 (Grade A+)
  Status: SECURE (>= 80)
============================================================================
```

***

## 3. GitHub Actions Automation (CI/CD)

```yaml
name: Exposed Files Audit
on: [push, pull_request]

jobs:
  exposed-files:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-Canada/exposed-files-pipeda-breach-auditor@v1
        with:
          target: https://your-site.ca
          strict: "true"
          format: "markdown"
```

***

## 4. Automated Tests

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Frequently Asked Questions (Legal & Technical FAQ)

### 1. How does this help prevent reportable breaches under PIPEDA and Québec Law 25?

Both PIPEDA Division 1.1 and Law 25 require reporting security breaches posing a real risk of significant harm. Blocking exposed `.env`, `.sql`, and `.git` paths prevents unauthorized data exfiltration.

### 2. Why does it validate content signatures instead of just HTTP 200?

Checking content signatures avoids false positives on modern frameworks that return HTTP 200 HTML pages for missing routes.

### 3. What should we do if an exposure is detected?

Remove the exposed artifact immediately, enforce WAF/server deny rules for dotfiles, and rotate all compromised secrets.

### 4. Can we enforce this check on every Canadian deployment?

Yes. Set `strict: "true"` in the GitHub Action to block any release with confirmed exposures.

### 5. Is it safe for production endpoints?

Yes. It performs only 12 read-only HTTP GET requests.

***

## Useful Links

* **Free Web Scanner:** https://tools.tavardt.com/ca/exposed-files-scanner/
* **Corporate Portal:** https://ag.tavardt.com/ca/
* **Technical Contact:** https://ag.tavardt.com/ca/contact/

***

## License

Distributed under the MIT License. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
