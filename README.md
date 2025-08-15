## iSCSI Storage Server:
iSCSI (Internet Small Computer Systems Interface) is a protocol that allows SCSI commands to be sent over a TCP/IP network.  

In simple words: it lets you share **block storage** over Ethernet so a remote system can use it like a **local disk**.


### Typical uses:

- SAN (Storage Area Network)
- Shared storage for virtualization (VMware, KVM, etc.)
- Database clusters 
- Backup targets


### Architecture & Components:

_Two main roles:_
| Role          | Description                                                        |
| ------------- | ------------------------------------------------------------------ |
| **Target**    | The iSCSI server providing storage (exports LUNs/disks).           |
| **Initiator** | The iSCSI client that connects to the target and uses the storage. |


### Prerequisites:
- At least 1 dedicated network interface for storage traffic. For production, 1GbE minimum (10GbE+ preferred).
- Ensure both client and server have synchronized clocks (**NTP/Chrony**).
- Require packages: on server `targetcli` or `scsi-target-utils` and on client `iscsi-initiator-utils`
- Port 3260/TCP open


#### Environment:


- iSCSI Target or Server: 10.1.1.40
- iSCSI Client: 10.1.1.10





---
---




## Configure iSCSI Target or Server:


```
### CentOS/RHEL: (Package for Server)

yum install targetcli -y
```


```
### Ubuntu/Debian:

apt install targetcli
```



### Create a Storage block or file-backed LUN:

`targetcli` is a command-line tool used to manage the configuration of storage targets on Linux systems, including iSCSI, Fibre Channel, and other types of targets. It provides a unified interface for managing different types of storage targets and is commonly used to set up iSCSI targets.

- IQN Naming Convention follow standard format:
```
iqn.YYYY-MM.<domain>:<name>
```

- Target: iqn.2025-08.net.technbd:ocrdisk1
- Initiator: iqn.2025-08.net.technbd:node1


_On iSCSI Target or Server:_
```
lsblk

NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda           8:0    0  100G  0 disk
├─sda1        8:1    0    2M  0 part
├─sda2        8:2    0    2G  0 part /boot
└─sda3        8:3    0   98G  0 part
  ├─rl-root 253:0    0   90G  0 lvm  /
  └─rl-swap 253:1    0    8G  0 lvm  [SWAP]
sdb           8:16   0   20G  0 disk
sdc           8:32   0   30G  0 disk
```


```
targetcli

/> ls

o- / .................................................... [...]
  o- backstores ......................................... [...]
  | o- block ............................................ [Storage Objects: 0]
  | o- fileio ........................................... [Storage Objects: 0]
  | o- pscsi ............................................ [Storage Objects: 0]
  | o- ramdisk .......................................... [Storage Objects: 0]
  o- iscsi .............................................. [Targets: 0]
  o- loopback ........................................... [Targets: 0]
```




### Step-1:
Create a backstore (a storage object that will be exported as an iSCSI target):

```
/> backstores/block create ocr_disk1 /dev/sdb


Created block storage object ocr_disk1 using /dev/sdb.


/> ls
```



### Step-2:
Create an iSCSI target for IQN (TPG: Target Portal Group):

```
/> iscsi/ create iqn.2025-08.net.technbd:ocrdisk1


Created target iqn.2025-08.net.technbd:ocrdisk1.
Created TPG 1.
Global pref auto_add_default_portal=true
Created default portal listening on all IPs (0.0.0.0), port 3260.


/> iscsi/ ls
```



### Step-3:
Create a LUN (Logical Unit Number) and associate it with the backstore:

```
/> iscsi/iqn.2025-08.net.technbd:ocrdisk1/tpg1/luns create /backstores/block/ocr_disk1


Created LUN 0.


/> iscsi/iqn.2025-08.net.technbd:ocrdisk1/tpg1/luns ls
```


### Step-4:
Configure ACLs for the TPG, to limit the access to iSCSI Target for cleints:

```
/> iscsi/iqn.2025-08.net.technbd:ocrdisk1/tpg1/acls create iqn.2025-08.net.technbd:node1


Created Node ACL for iqn.2025-08.net.technbd:node1
Created mapped LUN 0.


/> iscsi/iqn.2025-08.net.technbd:ocrdisk1/tpg1/acls ls
```





### Step-5:
Create a Portal and here is Saver IP:

```
/> iscsi/iqn.2025-08.net.technbd:ocrdisk1/tpg1/portals/ ls

/> iscsi/iqn.2025-08.net.technbd:ocrdisk1/tpg1/portals/ delete 0.0.0.0 ip_port=3260

/> iscsi/iqn.2025-08.net.technbd:ocrdisk1/tpg1/portals/ create 10.1.1.40 3260


Using default IP port 3260
Created network portal 10.1.1.40:3260.

```


```
/> saveconfig


Configuration saved to /etc/target/saveconfig.json
```


```
/> exit


Global pref auto_save_on_exit=true
Last 10 configs saved in /etc/target/backup/.
Configuration saved to /etc/target/saveconfig.json
```



```
/> ls
o- / ....................................................................................................................... [...]
  o- backstores ............................................................................................................ [...]
  | o- block ................................................................................................ [Storage Objects: 1]
  | | o- ocr_disk1 ..................................................................... [/dev/sdb (20.0GiB) write-thru activated]
  | |   o- alua ................................................................................................. [ALUA Groups: 1]
  | |     o- default_tg_pt_gp ..................................................................... [ALUA state: Active/optimized]
  | o- fileio ............................................................................................... [Storage Objects: 0]
  | o- pscsi ................................................................................................ [Storage Objects: 0]
  | o- ramdisk .............................................................................................. [Storage Objects: 0]
  o- iscsi .......................................................................................................... [Targets: 1]
  | o- iqn.2025-08.net.technbd:ocrdisk1 ................................................................................ [TPGs: 1]
  |   o- tpg1 ............................................................................................. [no-gen-acls, no-auth]
  |     o- acls ........................................................................................................ [ACLs: 1]
  |     | o- iqn.2025-08.net.technbd:node1 ...................................................................... [Mapped LUNs: 1]
  |     |   o- mapped_lun0 ........................................................................... [lun0 block/ocr_disk1 (rw)]
  |     o- luns ........................................................................................................ [LUNs: 1]
  |     | o- lun0 ................................................................ [block/ocr_disk1 (/dev/sdb) (default_tg_pt_gp)]
  |     o- portals .................................................................................................. [Portals: 1]
  |       o- 10.1.1.40:3260 ................................................................................................. [OK]
  o- loopback ....................................................................................................... [Targets: 0]
/>
```





```
systemctl enable target
systemctl start target
systemctl status target
```





---
---




## Install & Configure iSCSI Initiator (Client):

`iscsiadm` is a command-line tool used to manage iSCSI (Internet Small Computer System Interface) connections on Linux systems. iSCSI is a protocol that allows SCSI commands to be sent over a network, enabling storage devices to be shared between multiple servers



### Install the initiator:

```
### CentOS/RHEL: (Package for Client)

yum install iscsi-initiator-utils -y
```


```
### Ubuntu/Debian:

apt install open-iscsi
```


### iSCSI Initiator/Client Configure:


_Set the initiator name:_
```
vim /etc/iscsi/initiatorname.iscsi

InitiatorName=iqn.2025-08.net.technbd:node1

```


```
systemctl enable iscsid
systemctl start iscsid
systemctl status iscsid
```






### Discover the target:


```
man iscsiadm


EXAMPLES
      Discover targets at a given IP address:
      iscsiadm --mode discoverydb --type sendtargets --portal 192.168.1.10 --discover

      Login, must use a node record id found by the discovery:
      iscsiadm --mode node --targetname iqn.2001-05.com.doe:test --portal 192.168.1.1:3260 --login

      Logout:
      iscsiadm --mode node --targetname iqn.2001-05.com.doe:test --portal 192.168.1.1:3260 --logout
```




```
iscsiadm --mode discoverydb --type sendtargets --portal 10.1.1.40 --discover

Or,

iscsiadm -m discoverydb -t sendtargets -p 10.1.1.40 --discover
```


```
### Output:

10.1.1.40:3260,1 iqn.2025-08.net.technbd:ocrdisk1
```


### Login:

```
### Syntax:

iscsiadm --mode node --targetname <target_iqn_name> --portal 10.1.1.40:3260 --login
```


```
iscsiadm --mode node --targetname iqn.2025-08.net.technbd:ocrdisk1 --portal 10.1.1.40:3260 --login

or,

iscsiadm -m node -T iqn.2025-08.net.technbd:ocrdisk1 -p 10.1.1.40:3260 -l 
```



```
### Output:

Login to [iface: default, target: iqn.2025-08.net.technbd:ocrdisk1, portal: 10.1.1.40,3260] successful.
```


### Logout: (To disconnect from iSCSI storage)

```
### Syntax:

iscsiadm --mode node --targetname <target_iqn_name> --portal 10.1.1.40:3260 --logout
```


```
iscsiadm --mode node --targetname iqn.2025-08.net.technbd:ocrdisk1 --portal 10.1.1.40:3260 --logout

or,

iscsiadm -m node -T iqn.2025-08.net.technbd:ocrdisk1 -p 10.1.1.40:3260 -u
```


```
### Output:

Logging out of session [sid: 1, target: iqn.2025-08.net.technbd:ocrdisk1, portal: 10.1.1.40,3260]
Logout of [sid: 1, target: iqn.2025-08.net.technbd:ocrdisk1, portal: 10.1.1.40,3260] successful.
```


### List Active iSCSI Sessions:

```
iscsiadm -m session
```


```
iscsiadm -m session --rescan
```



### Remove the Discovered Target:

#### Logout:
```
iscsiadm --mode node --targetname iqn.2025-08.net.technbd:ocrdisk1 --portal 10.1.1.40:3260 --logout
```


#### Remove the node record from initiator database: 

```
### Syntax: 

iscsiadm -m node -o delete -T <target_iqn_name>
```



```
iscsiadm -m node -o delete -T iqn.2025-08.net.technbd:ocrdisk1
```






### Mapping Major Numbers to Device Types:

- The major device number indicates the type of device or the driver associated with the device. 
- The minor device number is used by the driver to distinguish between different devices it controls. For example, different partitions on the same hard drive will have the same major number but different minor numbers.

Here are some common major numbers and their corresponding device types:

- 1: Memory devices (e.g., /dev/mem, /dev/kmem).
- 3: First IDE hard disk driver (e.g., /dev/hda).
- 8: SCSI disk devices (e.g., /dev/sda, /dev/sdb).
- 11: SCSI CD-ROM devices.
- 22: Second IDE hard disk driver.
- 179: MMC/SD card devices.



```
cat /proc/partitions

major minor  #blocks  name

  11        0    1048575 sr0
   8       32   31457280 sdc
   8       33   31456256 sdc1
   8       16   20971520 sdb
   8       17   20970496 sdb1
   8        0  104857600 sda
   8        1       2048 sda1
   8        2    2097152 sda2
   8        3  102757376 sda3
 252        0   85979136 dm-0
 252        1   16777216 dm-1
   8       48   20971520 sdd
```






### Verify:

```
cat /proc/scsi/scsi
```


```
lsscsi

Or,

lsscsi -s 

[1:0:0:0]    cd/dvd  NECVMWar VMware IDE CDR10 1.00  /dev/sr0   1.07GB
[2:0:0:0]    disk    VMware,  VMware Virtual S 1.0   /dev/sda    107GB
[2:0:1:0]    disk    VMware,  VMware Virtual S 1.0   /dev/sdb   21.4GB
[2:0:2:0]    disk    VMware,  VMware Virtual S 1.0   /dev/sdc   32.2GB
[3:0:0:0]    disk    LIO-ORG  ocr_disk1        4.0   /dev/sdd   21.4GB
```





```
lsblk

lsblk
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda           8:0    0  100G  0 disk
├─sda1        8:1    0    2M  0 part
├─sda2        8:2    0    2G  0 part /boot
└─sda3        8:3    0   98G  0 part
  ├─ol-root 252:0    0   82G  0 lvm  /
  └─ol-swap 252:1    0   16G  0 lvm  [SWAP]
sdb           8:16   0   20G  0 disk
└─sdb1        8:17   0   20G  0 part
sdc           8:32   0   30G  0 disk
└─sdc1        8:33   0   30G  0 part
sdd           8:48   0   20G  0 disk
sr0          11:0    1 1024M  0 rom
```


At this point — you have working iSCSI shared storage between a Rocky Linux target and initiator.

