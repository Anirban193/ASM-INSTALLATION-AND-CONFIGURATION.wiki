Introduction to ASM Disk Management
 ASM manages storage using:

  * Disk Groups
  * ASM Disks
  * Failgroups
 ASM distributes data automatically across disks using striping and mirroring. Disk redundancy ensures data protection against disk failure.

 Disk Redundancy in ASM
Disk redundancy defines how data is mirrored inside a disk group.

 When creating a disk group, redundancy level must be specified.

 Types of Redundancy
 External Redundancy
* No mirroring at ASM level
* Protection handled by storage (SAN/RAID)
* Requires minimum 1 disk
Create diskgroup:
<img width="1073" height="336" alt="image" src="https://github.com/user-attachments/assets/394250fa-9a0f-4ef1-aae6-f904ab15e3e2" />

 Normal Redundancy
* Two-way mirroring
* Requires minimum 2 failure groups
* Data stored in two copies
Create diskgroup:
<img width="643" height="92" alt="image" src="https://github.com/user-attachments/assets/d4d7e54a-9e8d-4cf9-aa4d-63ed6a8d5669" />

 High Redundancy
* Three-way mirroring
* Requires minimum 3 failure groups
* Data stored in three copies
Create diskgroup:
<img width="633" height="107" alt="image" src="https://github.com/user-attachments/assets/8ef36159-30c6-4cb3-bb90-3ba4aac8b243" />

Checking Diskgroup Redundancy





