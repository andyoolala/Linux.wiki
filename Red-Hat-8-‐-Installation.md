## Settings

### Setup repository using  Local CD Drive's
1. Insert CD/DVD from VM or Physical device
2. Mount cdrom drives
```
$ mkdir /mnt/rhel_iso
$ mount -r /dev/cdrom /mnt/rhel_iso
```
3. Setup repository
```
$ vi /etc/yum.repos.d/rhel_iso.repo
[LocalRepo_BaseOS]
name=LocalRepository_BaseOS
baseurl=file:///mnt/rhel_iso/BaseOS
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

[LocalRepo_AppStream]
name=LocalRepository_AppStream
baseurl=file:///mnt/rhel_iso/AppStream
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

```
### Subscription to red hat 
1. check website of subscription reachable

```
curl -v  https://subscription.rhn.redhat.com/subscription/ --cacert /etc/rhsm/ca/redhat-uep.pem
```
> if through proxy needed, using options `--proxy $proxy_server:$port`

2. check current repository is empty

```
$ yum repolist
Updating Subscription Management repositories.
Unable to read consumer identity

This system is not registered with an entitlement server. You can use subscription-manager to register.

No repositories available

```

4. setup Red Hat Subscription Manager (Option)

```diff
$ vi /etc/rhsm/rhsm.conf
+ proxy_hostname = $proxy_server
+ proxy_port = 8080
- auto_registration = 0
- auto_registration_interval = 60
```
> if through proxy needed

5. register to Red Hat

```
$ subscription-manager register --username ${rh_web_user} --password 'XXXXXXXXXXX'
Registering to: subscription.rhsm.redhat.com:443/subscription
The system has been registered with ID: dba72348-f64b-401f-bf22-cfaaecbd6b0c
The registered system name is: XXXXX.domain.com

$ subscription-manager attach --auto
Installed Product Current Status:
Product Name: Red Hat Enterprise Linux for x86_64
Status:       Subscribed


$ subscription-manager list
+-------------------------------------------+
    Installed Product Status
+-------------------------------------------+
Product Name:   Red Hat Enterprise Linux for x86_64
Product ID:     479
Version:        8.7
Arch:           x86_64
Status:         Subscribed
Status Details:
Starts:         09/16/2022
Ends:           09/16/2023
```

6. check subscription status on https://www.redhat.com/

Customer Portal > Subscriptions > Systems

### NTP settings

1. install chrony 
```
$>yum install chrony
```
2. indicate time server
```diff
$>vi /etc/chrony.conf
+ server XXX.XXX.XXX.XXX
```

3. take config effect
```
$ systemctl start chronyd
$ chronyc -a makestep
```
### SNMP settings
1. install snmp 
```
$ yum install net-snmp
```
2. change snmp default community string
``` diff
$ vi /etc/snmp/snmpd.conf
-com2sec notConfigUser  default       public
+com2sec notConfigUser  default       winfoundry
+view    all           included   .1
-access  notConfigGroup ""      any       noauth    exact  systemview none none
+access  notConfigGroup ""      any       noauth    exact  all none none
```
3. take config effect
```
$ service snmpd restart
```
### Nameserver settings

```diff
$ vi /etc/resolv.conf
+ search domain.com
+ nameserver XXX.XXX.XXX.XXX
```

### windows account integration

1. install required package
``` bash
$ dnf install realmd sssd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation authselect-compat
```
2. discover domain

``` bash
$ realm  discover
winfoundry.com
  type: kerberos
  realm-name: DOMAIN.COM
  domain-name: domain.com
  configured: no
  server-software: active-directory
  client-software: sssd
  required-package: oddjob
  required-package: oddjob-mkhomedir
  required-package: sssd
  required-package: adcli
  required-package: samba-common-tools
```

3. setup hostname to FQDNs

```bash
 hostnamectl set-hostname ${hostname}.domain.com
```

4. join to active directory

```
realm join -U $domain_admin domain.com
```

5. edit sssd.conf
```diff
[sssd]
domains = domain.com
config_file_version = 2
services = nss, pam

[domain/winfoundry.com]
ad_domain = domain.com
krb5_realm = DOMAIN.COM
+ default_domain_suffix = domain.com
realmd_tags = manages-system joined-with-adcli
cache_credentials = True
id_provider = ad
krb5_store_password_if_offline = True
default_shell = /bin/bash
ldap_id_mapping = True
- use_fully_qualified_names = True
+ use_fully_qualified_names = False
fallback_homedir = /home/%u@%d
access_provider = ad
+ simple_allow_users = domain_user
+ simple_allow_groups =

```

> See also ,[sssd guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/windows_integration_guide/index)


### Assign privileges user to sudoers
```
$ vi /etc/sudoers.d/sysadmin
Privelges_user  ALL=(ALL)       ALL
```

### Assign privileges user to sudoers
```diff
$ visudo
+ User_Alias ADMINS = hanchenj
+ ADMINS  ALL=(ALL)       ALL
```

### Enhance ssh security
1. disable root login from remote

```diff
$ vi /etc/ssh/sshd_config
- PermitRootLogin yes
+ PermitRootLogin no
$ systemctl restart sshd
```

2. enhance encryption mechanism

```diff
$ vi /etc/sysconfig/sshd
- #CRYPTO_POLICY=
+ CRYPTO_POLICY=
$ vi /etc/ssh/sshd_config
+ Ciphers aes128-ctr,aes192-ctr,aes256-ctr
$ systemctl restart sshd
```
