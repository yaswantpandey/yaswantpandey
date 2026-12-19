# 25 Python security projects

[Back to my GitHub profile](https://github.com/yaswantpandey)

Each project has its own repository, setup guide and tests. Choose one exercise or follow a sign-in from authentication through investigation.

## Try the incident response lab

This exercise uses synthetic records and the Python standard library. With Python 3.12 or later installed, run the following commands. On Windows, use `py` in place of `python3`.

```bash
git clone https://github.com/yaswantpandey/cybersecurity-incident-lab.git
cd cybersecurity-incident-lab
python3 main.py --quiz
```

Compare the [login events](https://github.com/yaswantpandey/cybersecurity-incident-lab/blob/main/evidence/logins.csv) with the [system log](https://github.com/yaswantpandey/cybersecurity-incident-lab/blob/main/evidence/sample.log). Which events belong to the same account? Which conclusions would require more evidence?

## Accounts and authentication

- [Password Strength Checker](https://github.com/yaswantpandey/password-strength-checker) — Review a practice password offline and identify common patterns.
- [Secure Password Generator](https://github.com/yaswantpandey/secure-password-generator) — Generate passwords with configurable character sets.
- [Python Login and Sessions](https://github.com/yaswantpandey/python-login-auth-system) — Follow registration, sign-in, lockout and logout with SQLite sessions.
- [Two-Factor Authentication with Flask](https://github.com/yaswantpandey/flask-totp-2fa) — Enroll a TOTP authenticator and try one-time recovery codes.
- [Encrypted Password Vault](https://github.com/yaswantpandey/encrypted-password-vault) — Set up an encrypted vault for practice credentials.

## File protection and integrity

- [File Encryption App](https://github.com/yaswantpandey/file-encryption-app) — Encrypt a file, restore it and test what happens when a chunk changes.
- [Text Encryption App](https://github.com/yaswantpandey/text-encryption-app) — Turn text into an authenticated token and restore it with a password.
- [SHA-256 File Integrity Monitor](https://github.com/yaswantpandey/sha256-file-integrity) — Compare a working directory with a saved SHA-256 manifest.
- [Encrypted File Handoff](https://github.com/yaswantpandey/encrypted-file-handoff) — Prepare an encrypted file for handoff using a separate transfer key.

## Web application security

- [URL Safety Checker](https://github.com/yaswantpandey/url-safety-checker) — Identify the actual hostname in a URL without visiting the page.
- [Phishing Form Detector](https://github.com/yaswantpandey/phishing-form-detector) — Check where a password form in saved HTML would send its data.
- [SQL Injection Prevention Lab](https://github.com/yaswantpandey/sql-injection-prevention) — See how SQLite handles an apostrophe in a parameterized query.
- [XSS Markup Review](https://github.com/yaswantpandey/xss-markup-review) — Locate inline event handlers and script elements in saved HTML.
- [HTTP Security Header Review](https://github.com/yaswantpandey/http-security-header-review) — Check a saved response for missing browser policies and cookie attributes.

## Networks and traffic

- [Local TCP Listener Inventory](https://github.com/yaswantpandey/local-tcp-listeners) — Identify TCP listeners on your own computer.
- [IP and Subnet Calculator](https://github.com/yaswantpandey/ip-subnet-calculator) — Find subnet boundaries for IPv4 and IPv6 addresses.
- [Firewall Rule Simulator](https://github.com/yaswantpandey/firewall-rule-simulator) — Compare the first matching allow or deny rule for two source addresses.
- [PCAP Protocol Analyzer](https://github.com/yaswantpandey/pcap-protocol-analyzer) — Count protocols in a saved Ethernet capture or use the built-in sample.
- [Wi-Fi Security Review](https://github.com/yaswantpandey/wifi-security-review) — Review authentication and cipher settings in a Wi-Fi inventory.
- [DNS Lookup CLI](https://github.com/yaswantpandey/dns-lookup-cli) — Try a forward or reverse lookup with the system resolver.

## Detection and incident response

- [Keylogger Indicator Review](https://github.com/yaswantpandey/keylogger-indicator-review) — Correlate keyboard-monitoring indicators in exported process events.
- [Malware Hash Scanner](https://github.com/yaswantpandey/malware-hash-scanner) — Match a harmless classroom file against a list of known hashes.
- [Brute-Force Login Detector](https://github.com/yaswantpandey/brute-force-login-detector) — Compare sign-in failure bursts across different time windows.
- [System Log Analyzer](https://github.com/yaswantpandey/system-log-analyzer) — Find the first line reporting a denied request or service interruption.
- [Cybersecurity Incident Response Lab](https://github.com/yaswantpandey/cybersecurity-incident-lab) — Investigate a simulated sign-in and answer four questions about the evidence.

Use practice credentials and files you have permission to inspect. Review alerts in context before drawing conclusions.
