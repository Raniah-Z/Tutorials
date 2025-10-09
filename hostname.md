# [Tutorial] Changing Hostname on Linux
You can set a short hostname and an FQDN (Fully Qualified Domain Name)
## 1. Check current hostname
### a. Short hostname
```bash
hostname
# OR
hostnamectl
```
output:
```
[root@localhost ~]# hostname
localhost

[root@localhost ~]# hostnamectl
   Static hostname: localhost
         Icon name: computer-vm
           Chassis: vm
        Machine ID: <your machine id>
           Boot ID: <your boot id>
    Virtualization: vmware
  Operating System: Oracle Linux Server 8.10
       CPE OS Name: cpe:/o:oracle:linux:8:10:server
            Kernel: Linux 5.15.0-312.187.5.3.el8uek.x86_64
      Architecture: x86-64
```

### b. FQDN
```bash
hostname -f
# OR
hostname --fqdn
```
output:
```
[root@local ~]# hostname -f
localhost

[root@ORALOCAL ~]# hostname --fqdn
localhost
```
> [!NOTE]
> the FQDN hasn't been set yet, because it's still the same as short hostname

## 2. Set hostname permanently
```bash
hostnamectl set-hostname MYNEWHOSTNAME
```
*replace `MYNEWHOSTNAME`*
> [!NOTE]
> no need to configure FQDN here, we wil configure it later on /etc/hosts

## 3. Update /etc/hosts

```bash
vim /etc/hosts
```
add this line at the bottom:
```bash
192.168.160.130    ORALOCAL
```
for FQDN:
```bash
192.168.160.130     ORALOCAL.example.com    ORALOCAL
```
*replace the `ip`, `fqdn`, `hostname`* <br>
save with `!wq`

## 4. Fully apply changes
Exit from the shell and relog again:
```bash
exit
```

## 5. Verify hostname
Check the hostname again and test ping
### a. Short hostname
output:
```
[root@ORALOCAL ~]# hostname
ORALOCAL

[root@ORALOCAL ~]# ping ORALOCAL
PING ORALOCAL.example.com (192.168.160.130) 56(84) bytes of data.
64 bytes from ORALOCAL.example.com (192.168.160.130): icmp_seq=1 ttl=64 time=0.047 ms
64 bytes from ORALOCAL.example.com (192.168.160.130): icmp_seq=2 ttl=64 time=0.045 ms
64 bytes from ORALOCAL.example.com (192.168.160.130): icmp_seq=3 ttl=64 time=0.040 ms
^C
--- ORALOCAL.example.com ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2058ms
rtt min/avg/max/mdev = 0.040/0.044/0.047/0.003 ms

```

### b. FQDN
```bash
hostname -f
```
output:
```
[root@ORALOCAL ~]# hostname -f
ORALOCAL.example.com

[root@ORALOCAL ~]# ping ORALOCAL.example.com
PING ORALOCAL.example.com (192.168.160.130) 56(84) bytes of data.
64 bytes from ORALOCAL.example.com (192.168.160.130): icmp_seq=1 ttl=64 time=0.054 ms
64 bytes from ORALOCAL.example.com (192.168.160.130): icmp_seq=2 ttl=64 time=0.045 ms
64 bytes from ORALOCAL.example.com (192.168.160.130): icmp_seq=3 ttl=64 time=0.044 ms
^C
--- ORALOCAL.example.com ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2030ms
rtt min/avg/max/mdev = 0.044/0.047/0.054/0.009 ms
```
