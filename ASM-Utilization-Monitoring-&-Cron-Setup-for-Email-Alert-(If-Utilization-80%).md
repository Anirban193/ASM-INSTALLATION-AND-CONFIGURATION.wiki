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