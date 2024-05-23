## Subscribe to red hat

```
$> subscription-manager register --username XXXXXXX--password 'XXXXXXX'
$> subscription-manager attach --auto
$> subscription-manager list
+-------------------------------------------+
    Installed Product Status
+-------------------------------------------+
Product Name:   Red Hat Enterprise Linux for x86_64
Product ID:     479
Version:        8.9
Arch:           x86_64
Status:         Subscribed
Status Details:
Starts:         09/16/2023
Ends:           09/16/2024
```

## check if a RHEL is advisory to a RHSA
`yum --security check-update RHSA-XXXX:XXXX`
## check if a RHEL is vulnerable to a specific CVE

` yum updateinfo info --cve CVE-XXXX-XXXX`

## security update 

check security update need to be applied on this host

`yum --security check-update`

apply updates

`yum update --security`

## check update result

`yum history`

```
Updating Subscription Management repositories.
ID     | Command line                                                                                                                                                                           | Date and time    | Action(s)      | Altered
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
     8 | install yum-utils                                                                                                                                                                      | 2024-03-28 09:29 | Install        |    1
     7 | update --security                                                                                                                                                                      | 2024-03-28 09:17 | I, O, U        |  349 EE
     6 | install python3                                                                                                                                                                        | 2023-05-12 17:33 | Install        |    3
     5 | -y install nfs-utils                                                                                                                                                                   | 2023-05-08 11:19 | Install        |    4  <
     4 | install slirp4netns                                                                                                                                                                    | 2022-08-31 14:29 | Install        |    2 >
     3 | install fuse-overlayfs                                                                                                                                                                 | 2022-08-31 14:29 | Install        |    2  <
     2 | install net-snmp                                                                                                                                                                       | 2022-08-25 16:40 | Install        |    6 >
     1 |                                                                                                                                                                                        | 2022-08-25 09:20 | Install        |  674 EE
```

query update detail packages and logs

`yum history  info 7`

## check if needs a full reboot

install yum-utils

`yum install yum-utils`

check if reboot is pending

`needs-restarting -r`

> [See also](https://access.redhat.com/solutions/10021)

