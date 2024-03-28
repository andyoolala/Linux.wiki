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

## security update 

check security update need to be applied on this host

`yum --security check-update`

apply updates

`yum update --security`

## check if needs a full reboot

install yum-utils

`yum install yum-utils`

check if reboot is pending

`needs-restarting -r`

> [See also](https://access.redhat.com/solutions/10021)

