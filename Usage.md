## List
### list all template  
```
vt list

# Example output:
+------------+--------------------------------+---------+------------------------+-----------------------------+
| ID         | NAME                           | AUTHOR  | TECHNOLOGIES           | TAGS                        |
+------------+--------------------------------+---------+------------------------+-----------------------------+
| juice-shop | OWASP Juice Shop               | hhsteam | javascript, typescript | owasp, nodejs               |
| web-dvwa   | Damn Vulnerable Web App (DVWA) | hhsteam | mysql, php             | dvwa, php, mysql, sqli, xss |
+------------+--------------------------------+---------+------------------------+-----------------------------+
```

### Filter by Tags

```
# List PHP-based templates
vt list --filter-tag=php
# or shorthand
vt list -t php

# List OWASP projects
vt list -t owasp

# Find SQL-related templates (mysql, sqli, etc.)
vt list -t sql

```

## Start

### Start a Vulnerable Environment

```
# Start DVWA (default provider: docker-compose)
vt start --id web-dvwa

# Start Juice Shop
vt start --id juice-shop

# Start with explicit provider (currently only docker-compose available)
vt start --id web-dvwa --provider docker-compose

```

## Stop

### Stop an Environment

```
# Stop DVWA
vt stop --id web-dvwa

# Stop with provider specified
vt stop --id web-dvwa --provider docker-compose
```