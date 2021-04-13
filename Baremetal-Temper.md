The baremetal temper aims to automate most part of the pod buildup.

## what is it doing
* Gather information about the hardware and update Netbox accordingly (Serial#, MAC, …)
* Check hardware (vendor diagnostic tools, memory test)
* Check network cabling (using LLDP)
* Create DNS records for new nodes
* Create Ironic Node/Ports and validate with deployment (if needed)

## What it won’t do
* Deploy VMware vSphere Operating System
* Replace AWX and Ansible Playbooks

***

## lifecycle overview


