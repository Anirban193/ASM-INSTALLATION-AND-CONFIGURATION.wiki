# Introduction to ASM Disk Management
 ASM manages storage using:

  * Disk Groups
  * ASM Disks
  * Failgroups
 ASM distributes data automatically across disks using striping and mirroring. Disk redundancy ensures data protection against disk failure.

# Disk Redundancy in ASM
Disk redundancy defines how data is mirrored inside a disk group.

 When creating a disk group, redundancy level must be specified.

# Types of Redundancy
 ## External Redundancy
* No mirroring at ASM level
* Protection handled by storage (SAN/RAID)
* Requires minimum 1 disk
Create diskgroup:
<img width="1073" height="336" alt="image" src="https://github.com/user-attachments/assets/394250fa-9a0f-4ef1-aae6-f904ab15e3e2" />

## Normal Redundancy
* Two-way mirroring
* Requires minimum 2 failure groups
* Data stored in two copies
Create diskgroup:
<img width="643" height="92" alt="image" src="https://github.com/user-attachments/assets/d4d7e54a-9e8d-4cf9-aa4d-63ed6a8d5669" />

## High Redundancy
* Three-way mirroring
* Requires minimum 3 failure groups
* Data stored in three copies
Create diskgroup:
<img width="633" height="107" alt="image" src="https://github.com/user-attachments/assets/8ef36159-30c6-4cb3-bb90-3ba4aac8b243" />

# Checking Diskgroup Redundancy
<img width="739" height="210" alt="image" src="https://github.com/user-attachments/assets/12e33fa8-3c95-4308-a082-f18613ffab9d" />
### TYPE column shows:
* EXTERN
* NORMAL
* HIGH

# Disk Addition in ASM
Disks can be added online without downtime.
## Add Disk to Diskgroup
<img width="888" height="37" alt="image" src="https://github.com/user-attachments/assets/f7e50454-5023-4370-835d-4d0a7e0727d6" />
## Add Multiple Disks
<img width="1210" height="42" alt="image" src="https://github.com/user-attachments/assets/18bc7c20-6775-4792-9c3d-ec03ca80f29e" />
## Add Disk with Name
<img width="1004" height="40" alt="image" src="https://github.com/user-attachments/assets/ef13938f-568e-4e2b-9bd0-be19e504bce3" />

# Rebalancing in ASM
When disks are:

* Added
* Dropped
* Resized
ASM automatically redistributes data across disks. This process is called Rebalancing.

Rebalancing ensures:

## Even data distribution
## Improved performance
## Maintained redundancy

# Monitoring Rebalancing
## Check Rebalance Operation
<img width="1256" height="125" alt="image" src="https://github.com/user-attachments/assets/b2e1db01-17c9-447b-b3db-7f778c89463b" />
## Check Diskgroup Usage
<img width="809" height="197" alt="image" src="https://github.com/user-attachments/assets/ebc3cd44-174b-422a-b808-2f0c66c5ec80" />

# Rebalance Power
Rebalance power controls speed of rebalancing.

Range: 0–1024

Higher power → Faster rebalance → More CPU usage

## Set Rebalance Power During Disk Add
<img width="1065" height="41" alt="image" src="https://github.com/user-attachments/assets/8a0f4b3d-50cd-4610-bd35-747868c69ea6" />
## Modify Rebalance Power
<img width="586" height="49" alt="image" src="https://github.com/user-attachments/assets/956ce5d5-3b7a-4903-887d-815ba051a3be" />

# Dropping Disk from Diskgroup
<img width="575" height="45" alt="image" src="https://github.com/user-attachments/assets/395d7907-f382-42b6-9218-ff62def320f9" />
## Drop Disk Force (If Disk Failed)
<img width="647" height="51" alt="image" src="https://github.com/user-attachments/assets/668ddb9d-1479-4c3e-9af0-b4bcf2e6d0b6" />

# Checking ASM Disks
<img width="949" height="196" alt="image" src="https://github.com/user-attachments/assets/6ec0e9ca-0b75-4c04-ab31-a7911815f15c" />
### State values:
* NORMAL
* OFFLINE
* FAILED

