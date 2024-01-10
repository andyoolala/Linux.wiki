## Settings
### Repository settings
1. external source
```
$ vi /etc/apt/source.lst
deb http://tw.archive.ubuntu.com/ubuntu/ jammy main restricted
deb http://tw.archive.ubuntu.com/ubuntu/ jammy-updates main restricted
deb http://tw.archive.ubuntu.com/ubuntu/ jammy universe
deb-src http://tw.archive.ubuntu.com/ubuntu/ jammy universe
deb http://tw.archive.ubuntu.com/ubuntu/ jammy-updates universe
```
2. setup apt proxy (Options)
```
$ vi /etc/apt/apt.conf
Acquire::http::Proxy "http://XXX.XXX.XXX.XXX:XXXX";
```
> apply proxy server "tpemispr01" ACL
### ssh 
```
$ apt update
$ sudo apt update
$ sudo apt install openssh-server

$ ufw disable
$ sudo systemctl status ssh
```

### snmp
```
$ sudo apt install snmpd
$ sudo vim /etc/snmp/snmpd.conf
# agentaddress  127.0.0.1,[::1]w
agentAddress  udp:161,udp6:[::1]:161

# view   systemonly  included   .1.3.6.1.2.1.1
# view   systemonly  included   .1.3.6.1.2.1.25.1
view   all  included   .1

#rocommunity  public default -V systemonly
#rocommunity6 public default -V systemonly
rocommunity domain
```
### time server

```diff
$ sudo apt-get install ntp
$ sudo vim /etc/ntp.conf
+ server XXX.XXX.XXX.XXX
```
### join domain
```
$ sudo hostnamectl set-hostname hostname.domain.com
$ sudo apt install sssd-ad sssd-tools realmd adcli

$ sudo realm -v discover domain.com
 * Resolving: _ldap._tcp.domain.com
 * Performing LDAP DSE lookup on: XXX.XXX.XXX.XXX
 * Performing LDAP DSE lookup on: XXX.XXX.XXX.XXX
 * Successfully discovered: domain.com
domain.com
  type: kerberos
  realm-name: domain.COM
  domain-name: domain.com
  configured: no
  server-software: active-directory
  client-software: sssd
  required-package: sssd-tools
  required-package: sssd
  required-package: libnss-sss
  required-package: libpam-sss
  required-package: adcli
  required-package: samba-common-bin

$ sudo realm join -U $domain_user domain.com
```