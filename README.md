# linux
---------------------------------------------------------------------------------------------------------------------------------------------------------------
# RHEL 9 – Disk Quota Configuration
fdisk /dev/sdb
partprobe
mkfs.ext4 /dev/sdb1
mkdir /quota
vi /etc/fstab
/dev/sdb1 /quota ext4 defaults,usrquota,grpquota 0 0
mount -a
dnf install quota -y
quotacheck -cugm /quota
quotaon -vug /quota
useradd subha
passwd subha
setquota -u subha 6G 7G 0 0 /quota
setquota -u rahul 3G 4G 0 0 /quota
edquota -t
quota -u subha -s
repquota -as
su - subha
dd if=/dev/zero of=/quota/testfile bs=1M count=2048
----------------------------------------------------------------------------------------------------------------------------------------------------------------

