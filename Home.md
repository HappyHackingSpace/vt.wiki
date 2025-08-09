

## Overview


<img width="530" height="137" alt="image" src="https://github.com/user-attachments/assets/5601f3a8-7037-4fe5-8115-eb4182d8ab2e" />



Vulnerable Target (VT) is a CLI tool designed for security researchers and penetration testers to quickly deploy vulnerable environments. With its Docker Compose-based infrastructure, you can launch popular vulnerable applications with a single command.

## Purpose and Use Cases

- Security Education: Learn ethical hacking and penetration testing
- Vulnerability Research: Test CVEs and security vulnerabilities
- CTF Preparation: Practice for Capture The Flag competitions
- Security Tool Development: Test and validate security tools

## Installation

### Prerequisites
- Go 1.19+
- Docker & Docker Compose
- Git

### Clone the repository
```ssh
git clone https://github.com/HappyHackingSpace/vulnerable-target.git
cd vulnerable-target
go build -o vt cmd/vt/main.go
```