En construcción...

# Instalar cPanel/WHM.

## Networking Requirements:

* FQDN.

* Valid ip address, subnet address and default gateway.

* Ethernet device with a static IP & hostname.

* Disable OS Firewall.

* Disable SELinux.

## Hardware Requirements:

* Processor: 226 Mhz.

* RAM: 1GB Minimun.

* Disk Space: Minimun 20GB. 40GB recommended.

## Disable OS Firewall

`sudo iptables-save > ~/firewall.rules`

`sudo systemctl stop firewalld.service`

`sudo systemctl disable firewalld.service`

`sudo systemctl status firewalld.service`

## Disable SELinux

## Partitions
