# linux
---------------------------------------------------------------------------------------------------------------------------------------------------------------
# RHEL 9 – Disk Quota Configuration

## Commands

```bash
# Open disk partition utility
fdisk /dev/sdb

# Update partition table
partprobe

# Format partition with ext4 filesystem
mkfs.ext4 /dev/sdb1

# Create quota mount directory
mkdir /quota

# Open fstab configuration file
vi /etc/fstab

# Add the following line in /etc/fstab
/dev/sdb1 /quota ext4 defaults,usrquota,grpquota 0 0

# Mount all filesystems
mount -a

# Install quota package
dnf install quota -y

# Create quota database files
quotacheck -cugm /quota

# Enable user and group quotas
quotaon -vug /quota

# Create user and set password
useradd subha
passwd subha

# Set soft limit 6GB and hard limit 7GB for subha
setquota -u subha 6G 7G 0 0 /quota

# Set soft limit 3GB and hard limit 4GB for rahul
setquota -u rahul 3G 4G 0 0 /quota

# Configure quota grace period
edquota -t

# Check quota details of subha
quota -u subha -s

# Display quota report
repquota -as

# Switch to subha user
su - subha

# Test disk quota by creating a 2GB file
dd if=/dev/zero of=/quota/testfile bs=1M count=2048
```
----------------------------------------------------------------------------------------------------------------------------------------------------------------

