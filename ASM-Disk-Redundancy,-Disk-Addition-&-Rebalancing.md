# # Introduction to ASM Disk Management
### ASM manages storage using:

### ### * * Disk Groups
### ### * * ASM Disks
### ### * * Failgroups
### ### ASM distributes data automatically across disks using striping and mirroring. Disk redundancy ensures data protection against disk failure.

# # Disk Redundancy in ASM
### ### Disk redundancy defines how data is mirrored inside a disk group.

### ### When creating a disk group, redundancy level must be specified.

# # Types of Redundancy
### ### External Redundancy
### ### * * No mirroring at ASM level
### ### * * Protection handled by storage (SAN/RAID)
### ### * * Requires minimum 1 disk
### ### Create diskgroup:
