SOC SSH Brute Force Log Analyzer

What This Project Is

This is a Python-based log analysis tool built to simulate how a Security Operations Center (SOC) detects SSH brute-force attacks.

The purpose of the project is to take raw authentication logs and turn them into actionable security data, similar to what analysts work with in real SOC environments.

About This Project

I built this project as part of developing hands-on SOC and blue-team skills using Python. Rather than focusing on theory alone, the goal was to recreate a realistic detection workflow that mirrors how brute-force activity is identified, analyzed, and documented in real environments.

The project emphasizes clarity, reliability, and practical security thinking. Each component was designed to reflect how SOC analysts work with logs, apply detection thresholds, and produce structured output that can support incident response or SIEM ingestion.

What It Does

The tool:

Reads Linux SSH authentication logs

Identifies failed login attempts

Groups failures by source IP address

Flags IPs that exceed a configurable threshold

Outputs results in formats commonly used by SOC teams and SIEMs

Rather than only printing results to the terminal, the tool produces structured output that could realistically be ingested by a SIEM or used during incident triage.

Detection Logic Overview

Each failed SSH login is parsed using regular expressions

Failed attempts are counted per IP address

IPs with attempts greater than or equal to the configured threshold are marked HIGH RISK

Lower-volume activity is marked LOW RISK

This mirrors how brute-force detections are commonly implemented in SOC detection rules.

Features

Python-based log parsing

SSH brute-force detection logic

Configurable thresholds using command-line arguments

JSON and CSV output for analysis or SIEM ingestion

Timestamped detection results

Structured logging for visibility and troubleshooting

Project Structure

soc-log-analyzer/ ├── src/ │ └── main.py ├── logs/ │ └── auth.log ├── output/ │ ├── results.json │ ├── results.csv │ └── analyzer.log ├── tests/ ├── README.md └── requirements.txt

How to Run

From the project root directory:

python src/main.py --logfile logs/auth.log --threshold 3

The threshold value can be adjusted to simulate stricter or more relaxed detection logic.

Example Output

192.168.1.10 | Attempts: 3 | Risk: HIGH 203.0.113.50 | Attempts: 1 | Risk: LOW

Results are also written to the following files:

output/results.json

output/results.csv

output/analyzer.log

Why This Matters for SOC Work

SOC analysts regularly work with large volumes of authentication logs and need to quickly identify suspicious behavior.

This project demonstrates:

Log analysis skills

Detection logic design

Security automation using Python

Preparing security data in formats used by SOC teams

The workflow reflects the same thinking behind SIEM rules and brute-force detections used in production environments.

Future Improvements

Planned or potential enhancements include:

Windows Event Log support

IP reputation lookups

Wazuh or SIEM rule integration

Alerting through email or webhooks

Disclaimer

This project is for educational and defensive security purposes only.
