Welcome to the OAI wiki!

# INSTALLATION

## Core Network:

* Installing new Linux kernel (one that was optimized for OAI): in this case we are going to install the next kernel using the next terminal commands(Extracted from [Here](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/OpenAirKernelMainSetup)):
    
`$git clone https://gitlab.eurecom.fr/oai/linux-4.7.x.git`

`$cd linux-4.7.x`

`$sudo dpkg -i linux-headers-4.7.7-oaiepc_4.7.7-oaiepc-10.00.Custom_amd64.deb linux-image-4.7.7-oaiepc_4.7.7-oaiepc-10.00.Custom_amd64.deb`

After performed previous commands, reset the pc and choose "Advanced options for Ubuntu" to boot from OAI custom kernel.

* [Optional] disable Hyper-threading, P-state, C-state and CPU frequency scaling [In Bios and OS configuration]
* Install Dependencies for MME, HSS and SPGW:

Download the EPC source code using the next command

`$git clone https://gitlab.eurecom.fr/oai/openair-cn.git`

* Installation of MME, HSS and SPGW

* Configuration of MME, HSS and SPGW


