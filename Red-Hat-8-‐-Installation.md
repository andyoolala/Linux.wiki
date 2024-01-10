## Settings

### Setup repository using  Local CD Drive's
1. 
```
$ mkdir /mnt/rhel_iso
$ mount -r /dev/cdrom /mnt/rhel_iso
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