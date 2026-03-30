# Open Source Audit Project

## Student Information
- **Name:** B V Aakanksh
- **Roll Number:** [24MIM10059]

## Chosen Software
- **MySQL**

## Scripts Description
This repository contains a set of 5 Bash scripts created for an open-source audit and system management:

1. **`welcome-aak.sh` (System Information):** Displays a welcome screen with details about the Linux distribution, kernel version, current user, system uptime, current date/time, and basic OS license information.
2. **`inspect_new-aak.sh` (FOSS Package Inspector):** Uses `rpm` to verify if the chosen software (MySQL) is installed on the system, displaying its version, license information, and a short functional summary.
3. **`audit-aak.sh` (Disk and Permission Auditor):** Scans critical system directories (like `/etc`, `/var/log`, `/home`) as well as the configuration directory of the chosen software (`/etc/mysql`). It reports their size, permissions, and ownership.
4. **`new_log-aak.sh` (Log File Analyzer):** Scans a given system log file for a specific keyword (defaults to "error"). It returns the total frequency pattern and displays the last 5 matching lines.
5. **`manifesto_source-aak.sh` (Manifesto Generator):** Interactively prompts the user with questions regarding open-source values and dynamically generates a personalized text file (`manifesto_<username>.txt`) containing their open-source manifesto.

## Dependencies Required
To successfully run these scripts, you need a Linux environment with the following dependencies (most are pre-installed on standard distributions):
- **Shell Environment**: `bash`
- **Standard Linux Utilities**: `awk`, `grep`, `tail`, `du`, `ls`, `cat`, `date`, `whoami`, `uptime`
- **Package Manager**: `rpm` (Required by `inspect_new-aak.sh`. Ideal for RPM-based systems like Fedora, CentOS, or RHEL)

## Step-by-Step Instructions to Run on Linux

### Step 1: Open terminal and navigate to the directory
```bash
cd /path/to/repository
```

### Step 2: Make the scripts executable
You must grant execution permissions to all the scripts in the directory before running them:
```bash
chmod +x *-aak.sh
```

### Step 3: Run the individual scripts

**1. Running System Information**
```bash
./welcome-aak.sh
```

**2. Running FOSS Package Inspector**
```bash
./inspect_new-aak.sh
```

**3. Running Disk and Permission Auditor**
```bash
./audit-aak.sh
```
*(Note: Some directories might restrict access based on your user privileges. You can optionally run this with `sudo ./audit-aak.sh` to audit restricted directories without permission errors).*

**4. Running Log File Analyzer**
You need to provide the path to a log file. You can also optionally provide a keyword to search (it uses "error" by default).
```bash
./new_log-aak.sh /var/log/syslog "error"
```

**5. Running Manifesto Generator**
```bash
./manifesto_source-aak.sh
```
Simply follow the on-screen prompts to answer the 3 questions. It will generate and display your manifesto text file at the end.
