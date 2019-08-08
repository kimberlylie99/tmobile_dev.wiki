# Working on a Local Computer
## How to Install a Linux-Based Terminal
1. Open PowerShell as Administrator and run: `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`
2. Restart your computer when prompted
3. Download Ubuntu 18.04 from your Microsoft store or any Linux terminal 

## Accessing Linux Environment from Command Line
1. Open PowerShell as Administrator and run: `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`
2. Restart your computer when prompted
3. Open command prompt from your start menu
4. Type: `bash` 

## How to Install Python
1. Navigate to [Python.com](https://www.python.org/downloads/) and download a version 2.7.15+ or higher
2. Install pip on the WSL terminal: `pip install pip`

## How to Install Django
1. Install Django on the WSL terminal with: `pip install django`

# On a New Raspberry Pi
## Getting Started
1. Boot the Raspberry Pi
2. Navigate to the terminal
3. Navigate to Documents: `cd Documents/`
4. Clone the github repo: `git clone https://github.com/kimberlylie99/tmobile_dev.git`
5. If asked for a github username and password, use your personal account
6. Install Django

## Editing the Webpage
1. Navigate to web browser to access administration page: `http://localhost:8000/admin/`
2. Navigate to respective links
3. Use "page" (Automated page, Release page, Bug page) to add/edit the displayed data
4. Use "links" (Automated links, Release links, Bug links) to add/edit the attached links

## Displaying the Webpage
1. Log into testrail with personal username and password
2. Run from terminal: `python manage.py runserver`
3. Navigate to web browser to display webpage for user: `http://localhost:8000/tvision/`
4. Navigate to web browser to display administration page: `http://localhost:8000/admin/`