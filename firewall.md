# 📦 [Turorial] Open a port to the firewall on Linux


## 1. Check if firewalld is running
```bash
systemctl status firewalld
```
If it's not running (inactive or dead), run:
```bash
systemctl start firewalld
systemctl enable firewalld
```
## 2. Open a port
For example, to allow TCP port 9001:
```bash
firewall-cmd --permanent --add-port=9001/tcp
```
If you want UDP:
```bash
firewall-cmd --permanent --add-port=9001/udp
```
## 3. Apply the changes
For example, to allow TCP port 9001:
```bash
firewall-cmd --reload
```
## 4. Verify
```
[root@ORALOCAL ~]# firewall-cmd --list-ports
```
## 5. (Optional) Limit to specific IP
```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.10" port protocol="tcp" port="9001" accept'
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port protocol="tcp" port="9001" accept'
sudo firewall-cmd --reload

sudo firewall-cmd --permanent --new-ipset=my-allowed-ips --type=hash:ip

sudo firewall-cmd --permanent --ipset=my-allowed-ips --add-entry=192.168.1.10
sudo firewall-cmd --permanent --ipset=my-allowed-ips --add-entry=192.168.1.20
sudo firewall-cmd --permanent --ipset=my-allowed-ips --add-entry=192.168.1.30

sudo firewall-cmd --permanent --add-rich-rule='rule source ipset=my-allowed-ips port port=9001 protocol=tcp accept'
sudo firewall-cmd --reload

sudo firewall-cmd --reload
```

















<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>


> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.


(add your badges here)

>Note: _Your documentation is a direct reflection of your software, so hold it to the same standards._

## 🌟 Highlights

- Some functionality made easy!
- This problem handled
- etc.

## ℹ️ Overview

A paragraph explaining your work, who you are, and why you made it.

### ✍️ Authors

Mention who you are and link to your GitHub or organization's website.

## 🚀 Usage

_Show off what your software looks like in action! Try to limit it to one-liners if possible and don't delve into API specifics._

```py
>>> import mypackage
>>> mypackage.do_stuff()
'Oh yeah!'
```

## ⬇️ Installation

Simple, understandable installation instructions!

```bash
pip install my-package
```

And be sure to specify any other minimum requirements like Python versions or operating systems.

_You may be inclined to add development instructions here, don't._

## 💭 Feedback and Contributing

Add a link to the Discussions tab in your repo and invite users to open issues for bugs/feature requests.

This is also a great place to invite others to contribute in any ways that make sense for your project. Point people to your DEVELOPMENT and/or CONTRIBUTING guides if you have them.
