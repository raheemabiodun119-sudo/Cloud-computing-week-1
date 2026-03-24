# Cloud Computing Journey - Week 1

## Topics Covered
- Fundamentals of Cloud Computing
- Service Models: IaaS, PaaS, SaaS
- Deployment Models: Public, Private, Hybrid
- Major Cloud Providers (AWS, Azure, GCP)
- Introduction to Shell Programming

## Tools Installed
- Git for Windows (includes Git + Git Bash)
- Windows Subsystem for Linux (WSL)
- creation of azure account

# Environment Setup - Week 1

As part of my cloud computing journey, I prepared my development environment by installing essential tools.

## 1. Install Git for Windows
- Go to the official Git website: https://git-scm.com/download/win
- Download the latest installer for Windows.
- Run the installer:
  - Accept default options (Git Bash will be included).
  - Ensure "Git Bash Here" option is enabled for easy access.
- Verify installation:
  - Open Git Bash and run:
    ```bash
    git --version
    ```
  - You should see the installed version number.

## 2. Install Windows Subsystem for Linux (WSL)
- Open **PowerShell** as Administrator.
- Run the command:
  ```powershell
  wsl --install

## 3. Create Microsoft Azure Acccount 
- Go to https://azure.microsoft.com/free
- Sign up with your Microsoft account or create a new one.
- Provide required details (phone number, card for verification — no charges for free tier).
- Access the Azure Portal: https://portal.azure.com
- Verify setup:
  - Navigate to "All Services" and confirm you can see resources like Virtual Machines, Storage Accounts, etc.

These tools will help me manage code repositories and practice Linux commands directly on Windows.

## Example Script
A simple shell script to print system information:

```bash
#!/bin/bash
echo "Hello Cloud!"
echo "Today's date is: $(date)"
echo "Current user is: $(ray)"
echo "System uptime: $(uptime)"
