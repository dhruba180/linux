# linux
---------------------------------------------------------------------------------------------------------------------------------------------------------------
[BaseOS]
name=BaseOS Repository
baseurl=file:///dvd/BaseOS
enabled=1
gpgcheck=0

[AppStream]
name=AppStream Repository
baseurl=file:///dvd/AppStream
enabled=1
gpgcheck=0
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
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
# RHEL 9 – Apache HTTPD Virtual Host Configuration

## Step 1: Install Apache HTTPD
```bash
dnf install httpd -y
```

## Step 2: Start and Enable Apache Service
```bash
systemctl enable --now httpd
```

## Step 3: Create Website Directories
```bash
mkdir -p /var/www/site1
mkdir -p /var/www/site2
```

## Step 4: Create Website Files

For Website 1:
```bash
vi /var/www/site1/index.html
```

Add:
```html
<h1>Welcome to Website 1</h1>
```

For Website 2:
```bash
vi /var/www/site2/index.html
```

Add:
```html
<h1>Welcome to Website 2</h1>
```

## Step 5: Set Permissions
```bash
chmod -R 755 /var/www/site1
chmod -R 755 /var/www/site2
```

## Step 6: Create Virtual Host Configuration Directory
```bash
mkdir -p /etc/httpd/conf.d
```

## Step 7: Configure Virtual Hosts
```bash
vi /etc/httpd/conf.d/vhost.conf
```

Add the following configuration:

```apache
<VirtualHost *:80>
    ServerName site1.local
    DocumentRoot /var/www/site1

    <Directory /var/www/site1>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>

<VirtualHost *:80>
    ServerName site2.local
    DocumentRoot /var/www/site2

    <Directory /var/www/site2>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

## Step 8: Configure SELinux Permissions
```bash
semanage fcontext -a -t httpd_sys_content_t "/var/www/site1(/.*)?"
semanage fcontext -a -t httpd_sys_content_t "/var/www/site2(/.*)?"
restorecon -Rv /var/www/site1
restorecon -Rv /var/www/site2
```

## Step 9: Configure Firewall
```bash
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
```

## Step 10: Check Apache Configuration
```bash
httpd -t
```

## Step 11: Restart Apache
```bash
systemctl restart httpd
```

## Step 12: Configure Client Hosts File

On the client machine, edit the hosts file and add:

```text
SERVER_IP site1.local
SERVER_IP site2.local
```

For Linux:
```bash
vi /etc/hosts
```
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
# NFS Server and Client Configuration (RHEL 9)

## Part 1: NFS Server Configuration

### Step 1: Install NFS Packages
```bash
dnf install nfs-utils -y
```

### Step 2: Create Shared Directory
```bash
mkdir /nfsdata
```

### Step 3: Set Directory Permissions
```bash
chmod 777 /nfsdata
```

### Step 4: Create Test File
```bash
echo "Hello from NFS Server" > /nfsdata/test.txt
```

### Step 5: Configure NFS Exports
```bash
vim /etc/exports
```

Add the following line:
```bash
/nfsdata clientip(rw,sync,no_root_squash)
```

### Step 6: Export Shared Directory
```bash
exportfs -rav
```

### Step 7: Start and Enable NFS Service
```bash
systemctl enable --now nfs-server
```

### Step 8: Configure Firewall
```bash
firewall-cmd --permanent --add-service=nfs
firewall-cmd --permanent --add-service=mountd
firewall-cmd --permanent --add-service=rpc-bind
firewall-cmd --reload
```

### Step 9: Verify NFS Export
```bash
exportfs -v
```

---

## Part 2: NFS Client Configuration

### Step 1: Install NFS Packages
```bash
dnf install nfs-utils -y
```

### Step 2: Check Available NFS Shares
```bash
showmount -e SERVER_IP
```

### Step 3: Create Mount Directory
```bash
mkdir /mnt/nfs
```

### Step 4: Mount NFS Shared Directory
```bash
mount SERVER_IP:/nfsdata /mnt/nfs
```

### Step 5: Verify Mount
```bash
df -h
ls /mnt/nfs
```

### Step 6: Test NFS Sharing
```bash
echo "Hello from NFS Client" > /mnt/nfs/client.txt
```

Verify the file on the NFS server:
```bash
ls /nfsdata
```

---

## Part 3: Permanent NFS Mount (Optional)

### Step 1: Edit Fstab
```bash
vim /etc/fstab
```

Add:
```bash
SERVER_IP:/nfsdata  /mnt/nfs  nfs  defaults,_netdev  0  0
```

### Step 2: Test Configuration
```bash
mount -a
```

---

## Part 4: Verification Commands

### On NFS Server
```bash
systemctl status nfs-server
exportfs -v
ls /nfsdata
```

### On NFS Client
```bash
showmount -e SERVER_IP
df -h
ls /mnt/nfs
```
------------------------------------------------------------------------------------------------------------------------------------------------------------------
# RHEL 9 – Samba Server Configuration

## Commands

```bash
# Install Samba packages
dnf install samba* -y

# Enable Samba service
systemctl enable --now smb

# Configure firewall
firewall-cmd --permanent --add-service=samba
firewall-cmd --reload

# Create Samba user
useradd smbuser
passwd smbuser

# Add user to Samba database
smbpasswd -a smbuser

# Create shared directory
mkdir /share

# Set directory permissions
chmod 777 /share

# Configure SELinux context
chcon -t samba_share_t /share

# Open Samba configuration file
vim /etc/samba/smb.conf

# Add the following configuration at the end
[smbadata]
comment = smbdata
path = /share
writable = yes
browsable = yes
guest ok = no
valid users = smbuser

# Restart Samba service
systemctl restart smb

# Verify Samba configuration
testparm

# List available Samba shares
smbclient -L localhost -U smbuser

# Access Samba shared directory
smbclient //SERVER_IP/smbadata -U smbuser
```
------------------------------------------------------------------------------------------------------------------------------------------------------------------
# RHEL 9 – DNS Server Configuration

## Commands

```bash
# Install DNS packages
dnf install bind bind-utils -y

# Set hostname
hostnamectl set-hostname srv1.tata.com

# Configure hosts file
vi /etc/hosts
192.168.10.10 srv1.tata.com

# Configure DNS
vi /etc/resolv.conf
nameserver 192.168.10.10

# Open DNS configuration
vi /etc/named.conf

# Line 11: Add server IP
# Line 12: Comment out
# Line 19: Add allow-query
allow-query { any; };

# Open zone configuration
vi /etc/named.rfc1912.zones

# Add forward zone
zone "tata.com" IN {
    type master;
    file "forward.zone";
};

# Add reverse zone
zone "10.168.192.in-addr.arpa" IN {
    type master;
    file "reverse.zone";
};

# Go to named directory
cd /var/named

# Create forward zone file
cp named.localhost forward.zone
vi forward.zone

# Add records
@ IN SOA srv1.tata.com. root.tata.com. (
2026121701 3600 1800 604800 86400 )
@ IN NS srv1.tata.com.
srv1 IN A 192.168.10.10

# Create reverse zone file
cp named.loopback reverse.zone
vi reverse.zone

# Add records
@ IN SOA srv1.tata.com. root.tata.com. (
2026121701 3600 1800 604800 86400 )
@ IN NS srv1.tata.com.
10 IN PTR srv1.tata.com.

# Start DNS service
systemctl enable --now named

# Configure firewall
firewall-cmd --permanent --add-service=dns
firewall-cmd --reload

# Restart DNS service
systemctl restart named

# Test DNS
nslookup srv1.tata.com
nslookup 192.168.10.10
```
----------------------------------------------------------------------------------------------------------------------------------------------------------------
-------------------------------------------------------------------------------------------------------------------------------------------------------------------




