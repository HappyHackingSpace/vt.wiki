
This page explains the **Vulnerable Target** template structure and provides an example `index.yaml` format.

## 📁 Directory Structure

```
templates/
├── web-dvwa/
│   ├── index.yaml           # Template metadata (required)
│   └── docker-compose.yaml  # Container definitions (optional)
└── juice-shop/
    ├── index.yaml
    └── docker-compose.yaml
```

- **`index.yaml`** → Contains all template metadata, references, and setup methods.  
- **`docker-compose.yaml`** → Optional; defines containers if the project is deployed with Docker.  
- Each template lives inside its own folder.

---

## 📝 Template Format (index.yaml)

Full example:  
🔗 [example-template/index.yaml](https://github.com/HappyHackingSpace/vulnerable-target/blob/main/templates/example-template/index.yaml)  
All available examples:  
🔗 [templates/](https://github.com/HappyHackingSpace/vulnerable-target/tree/main/templates)

```yaml
---
id: example-template   # Template ID (must be unique)

info:
  name: Vulnerable Target
  author: hhsteam
  description: |
    Description of the Vulnerable Target goes here.
  references:
    - http://www.vulnerabletarget.com
  technologies:
    - php
    - mysql
  tags:
    - owasp
    - web
    - vulnerabilities
  metadata:  # additional metadata (optional)

providers:
  online:  # Intentionally vulnerable live targets
    targets:
      - vulnerabletarget.com

  llm:     # AI/LLM-based training content (optional)
    content: |
      # prompt:
      # model:
      # ...

  docker_compose:   # Docker deployment (optional)
    path: |
      version: '3'
      services:
        ...

  aws:    # AWS deployment (optional)
    path: |
      # CloudFormation/Terraform/Pulumi snippet

  gcp:    # GCP deployment (optional)
    path: |
      # CloudFormation/Terraform/Pulumi snippet

  azure:  # Azure deployment (optional)
    path: |
      # CloudFormation/Terraform/Pulumi snippet

  nix:    # Nix-based setup (optional)
    path: |
      { pkgs ? import <nixpkgs> {} }:
      pkgs.stdenv.mkDerivation {
        name = "vulnerable-target-env";
        # ...
      }

  custom:  # Custom shell-based setup/teardown (optional)
    setup: |
      # Shell script to set up environment
    teardown: |
      # Shell script to tear down environment
```

---

## 📌 Notes
- The `id` field **must be unique**.  
- The `info` section should clearly describe the purpose and scope of the template.  
- Under `providers`, you can define multiple deployment/setup methods.  
- Optional fields can be omitted, but leaving comments instead of empty values improves readability.  
- Each template can have its own independent setup method(s).  
