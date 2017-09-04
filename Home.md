Welcome to the OAI wiki!

# INSTALLATION

## Core Network:

### step_0 
Installing new Linux kernel (one that was optimized for OAI): in this case we are going to install the next kernel using the next terminal commands(Extracted from [Here](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/OpenAirKernelMainSetup)):
    
`$git clone https://gitlab.eurecom.fr/oai/linux-4.7.x.git`

`$cd linux-4.7.x`

`$sudo dpkg -i linux-headers-4.7.7-oaiepc_4.7.7-oaiepc-10.00.Custom_amd64.deb linux-image-4.7.7-oaiepc_4.7.7-oaiepc-10.00.Custom_amd64.deb`

### step_1
After performed previous commands, reset the pc and choose "Advanced options for Ubuntu" to boot from OAI custom kernel.

* [Optional] disable Hyper-threading, P-state, C-state and CPU frequency scaling [In Bios and OS configuration]
* Specify FQDN for EPC (Step 2 in [OAI_ref](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/HowToConnectCOTSUEwithOAIeNBNew))
Second, a fully qualified domain name (FQDN) needs to be set for the EPC (MME_GW) [1], before we use
the automated script to build eNB, EPC and HSS all at once. An example is as follows. Assume the
hostname is "nano". You may check it in /etc/hostname.

`$ cat /etc/hostname`

`nano`

Then fill the FQDN in /etc/hosts as follows:

`$ cat /etc/hosts`

127.0.0.1    localhost` 

`127.0.1.1    nano.openair4G.eur   nano`

`127.0.1.1    hss.openair4G.eur    hss`

`nano@nano:$ hostname`

`nano`

`nano@nano:$ hostname -f`

`nano.openair4G.eur`

* Install Dependencies for MME, HSS and SPGW:

Download the EPC source code using the next command

`$git clone https://gitlab.eurecom.fr/oai/openair-cn.git`

* Installation of MME, HSS and SPGW

* Configuration of MME, HSS and SPGW


