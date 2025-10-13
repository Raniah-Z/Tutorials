# [Tutorial] Set up Local Lab Virtual Machine

This page will explain how to setup lab VM for training purposes on local computer. The configuration will use the common minimum requirement.

## 1. Download VMWare Workstation Pro 17

- access broadcom website https://support.broadcom.com/group/ecx/downloads
- Go to **My Downloads**
- Click **HERE** on "Free Software Downloads available HERE"
- Search for **VMware Workstation Pro** and click it
- Choose **VMware Workstation Pro 17.0 for Windows**
- Choose the latest release, (e.g. 17.6.4)
- And click the download button

## 2. Download Oracle Linux 8

- Download page: https://yum.oracle.com/oracle-linux-isos.html
- select the Full iso release 8.10
- iso donwload link: https://yum.oracle.com/ISOS/OracleLinux/OL8/u10/x86_64/OracleLinux-R8-U10-x86_64-dvd.iso

> [!NOTE]
> You can download any iso that you need

## 3. Import new ISO and create new VM

Create a new virtual Machine
![alt text](image.png)

browse for the iso file
![alt text](image-1.png)

set storage to 40GB
![alt text](image-3.png)

set RAM to 4GB
![alt text](image-4.png)

click finish
![alt text](image-5.png)

## 4. Complete the VM setup

![alt text](<Screenshot (6).png>)

![alt text](<Screenshot (7).png>)

![alt text](image-6.png)

dont forget to turn on the network, if it hasn't.
![alt text](image-7.png)

check the ip so we can continue to remote using MobaXTerm
![alt text](image-8.png)

## 5. Test remote connection

![alt text](image-9.png)

Remote connection successfull
![alt text](image-10.png)
