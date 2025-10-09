# [Turorial] Open a port to the firewall on Linux
Instead of exposing all port on your VM, you can open only certain port that you needed to communicate externally. you can also filter/whitelist which ip who can access each port that you open.

## 1. Check if firewalld is running

```bash
systemctl status firewalld
```

If it's not running (inactive or dead), start and enable it:

```bash
systemctl start firewalld

systemctl enable firewalld
```
> [!TIP]
> enabling a service will set it to automatically start every time the server reboot

## 2. Open a port

For example, to allow TCP port 9001:

```bash
firewall-cmd --permanent --add-port=9001/tcp
```
*change the `port`. you can also change `tcp` to `udp` if you want.*


## 3. (Optional) Limit to specific IP
### a. Allow single ip
```bash
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.10" port protocol="tcp" port="9001" accept'
```
*change the `ip` and `port`*
### b. Allow a whole ip segment
or you can add /24 in the address to allow the whole ip segment (from 192.168.1.0 to 192.168.1.255):
```bash
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port protocol="tcp" port="9001" accept'
```

### c. Using ipset
you can save multiple ip in an ipset, then add it to the rule:
```bash
firewall-cmd --permanent --new-ipset=my-allowed-ips --type=hash:ip

firewall-cmd --permanent --ipset=my-allowed-ips --add-entry=192.168.1.10

firewall-cmd --permanent --ipset=my-allowed-ips --add-entry=192.168.1.20

firewall-cmd --permanent --ipset=my-allowed-ips --add-entry=192.168.1.30

firewall-cmd --permanent --add-rich-rule='rule source ipset=my-allowed-ips port port=9001 protocol=tcp accept'
```
*change the `ip`, `port`, `my-allowed-ips`*

## 4. Apply the changes
```bash
firewall-cmd --reload
```

## 5. Verify

```bash
firewall-cmd --list-ports
# output: 9001/tcp
```