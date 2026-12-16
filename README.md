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
# RHEL 9 – Mail Server Configuration

## Step 1: Install Required Packages

```bash
dnf install postfix dovecot s-nail -y
```

## Step 2: Configure Hostname

```bash
hostnamectl set-hostname mail.india.local
```

```bash
vi /etc/hosts
```

Add:

```text
192.168.10.10 mail.india.local mail
```

## Step 3: Configure Postfix

```bash
vi /etc/postfix/main.cf
```

Add or update the following parameters:

```ini
myhostname = mail.india.local
mydomain = india.local
myorigin = $mydomain
inet_interfaces = all
inet_protocols = ipv4
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
mynetworks = 127.0.0.0/8
home_mailbox = Maildir/
```

## Step 4: Configure Dovecot

```bash
vi /etc/dovecot/dovecot.conf
```

Set:

```ini
protocols = imap pop3
```

Open:

```bash
vi /etc/dovecot/conf.d/10-mail.conf
```

Set:

```ini
mail_location = maildir:~/Maildir
```

## Step 5: Create Email Users

```bash
useradd subha
passwd subha

useradd rahul
passwd rahul
```

## Step 6: Start and Enable Services

```bash
systemctl enable --now postfix
systemctl enable --now dovecot
```

## Step 7: Configure Firewall

```bash
firewall-cmd --permanent --add-service=smtp
firewall-cmd --permanent --add-service=imap
firewall-cmd --permanent --add-service=pop3
firewall-cmd --reload
```

## Step 8: Send Test Email

```bash
echo "Hello Rahul, testing mail server" | s-nail -s "Test Mail" rahul@india.local
echo "Test email body" | mail -s "Test Subject" user@example.com
```

## Step 9: Check Received Email

```bash
ls /home/rahul/Maildir/new/
```
