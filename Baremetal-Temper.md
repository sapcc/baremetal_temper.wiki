# baremetal temper

## what is it doing
* Gather information about the hardware and update Netbox accordingly (Serial#, MAC, …)
* Check Hardware (vendor diagnostic tools, memory test)
* Check Cabling (using LLDP)
* Create DNS records for new nodes
* Create Ironic Node/Ports and validate with deployment (if needed)

## pod lifecycle overview 