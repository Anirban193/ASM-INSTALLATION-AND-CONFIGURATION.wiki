# Introduction to ASM
Oracle Automatic Storage Management (ASM) is Oracle’s volume manager and file system designed specifically for Oracle Database files.

ASM manages:

* Datafiles
* Redo logs
* Control files
* Temp files
* Flash Recovery Area
ASM organizes storage into:

* Disk Groups
* Disks
* Failgroups
Monitoring ASM utilization is critical to prevent database outages due to diskgroup space exhaustion.

# Checking ASM Diskgroup Utilization
Connect to ASM instance:
<img width="873" height="322" alt="image" src="https://github.com/user-attachments/assets/b5c791c9-ebad-4834-95e3-a22fea31e1b1" />
## Basic Diskgroup Usage Query
<img width="1241" height="186" alt="image" src="https://github.com/user-attachments/assets/4c41da40-7b24-4e1c-92e1-911914cf5ac2" />
This shows:

* Total space
* Free space
* Used percentage

# Checking Individual Disk Usage
<img width="940" height="168" alt="image" src="https://github.com/user-attachments/assets/60e3a9f7-422b-4285-924a-4169196eec95" />
## Checking from Database Instance
If connected to DB (not ASM instance):
<img width="1254" height="166" alt="image" src="https://github.com/user-attachments/assets/8853dc42-d3cf-4664-871f-bffd484c12fc" />

# Why ASM Utilization Monitoring is Important
If diskgroup reaches 100%:

* Database hangs
* Cannot extend datafiles
* Archiver process stops
* Database may crash
Industry best practice:
* Alert at 75%
* Critical at 80–85%
# Shell Script for ASM Monitoring
Create a shell script:
As we have already created directory of '/u03/crontab/scripts', in this directory creating new file
<img width="582" height="56" alt="image" src="https://github.com/user-attachments/assets/e4dd0bde-f03f-4b63-b58a-0982728462ea" />
Script Content
Make it executable:
<img width="800" height="131" alt="image" src="https://github.com/user-attachments/assets/9c06ee13-e1ab-4911-970c-55486ba26941" />

# Testing the Script
Run manually:
<img width="635" height="64" alt="image" src="https://github.com/user-attachments/assets/e6f97371-bbf2-4ec4-b4ae-011ef156013e" />

# Cron Setup for Automated Monitoring
Edit crontab for oracle user:
<img width="475" height="39" alt="image" src="https://github.com/user-attachments/assets/510b51d2-c5cf-4d42-9521-29831d39c004" />
## Run Every 30 Minutes
<img width="765" height="529" alt="image" src="https://github.com/user-attachments/assets/2842e970-f496-444d-8424-7a90079ee950" />
<img width="419" height="60" alt="image" src="https://github.com/user-attachments/assets/92af7c3f-f45a-46e5-b090-b3422bc5d179" />

## Run every 1 Hour
<img width="695" height="538" alt="image" src="https://github.com/user-attachments/assets/3fd5c032-62ef-44fb-8457-222d410af41b" />
<img width="474" height="91" alt="image" src="https://github.com/user-attachments/assets/d8272af6-5135-478b-b8f4-5b561903af5b" />


