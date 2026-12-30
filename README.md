# BurpSuite-AutoSetup

A Windows automation script that sets up Burp Suite JAR cleanly with one run. It checks for required Java dependencies, installs what is missing, creates a desktop shortcut, and launches Burp Suite automatically.

## Why I Built This
Setting up Burp Suite manually on Windows means checking Java versions, downloading files, and fixing launch paths every time. I built this toolkit to automate the entire process so you can get straight into web application security testing.

## Features
- Checks whether Java Runtime Environment and JDK are already installed on Windows
- Automatically installs missing Java dependencies
- Sets up Burp Suite JAR cleanly
- Creates a desktop shortcut with a custom icon using `burp_suite.ico`
- Launches Burp Suite once setup finishes

## Files
- `install.ps1` runs the full Windows setup and shortcut creation flow
- `burp_suite.ico` provides the desktop shortcut icon
- `loader.jar` is the included Java launcher file

## Usage
1. Clone the repository.
```bash
git clone https://github.com/EngineerQadeer/BurpSuite-AutoSetup.git
cd BurpSuite-AutoSetup
```
2. Open PowerShell and run the setup script.
```powershell
.\install.ps1
```

## Author
Abdul Qadeer, BS Computer Science  
GitHub: https://www.github.com/engineerqadeer  
LinkedIn: https://www.linkedin.com/in/engineerqadeer
