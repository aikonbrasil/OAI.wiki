Welcome to the OAI wiki!

# INSTALLATION

## Core Network:

### step 0 
Installing new Linux kernel (one that was optimized for OAI): in this case we are going to install the next kernel using the next terminal commands(Extracted from [Here](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/OpenAirKernelMainSetup#ubuntu-16042-ltslinux-kernel-version-48-use-ubuntu-1604-for-develop-branch)):

#### Power Management
* Edit the grub configuration file, it could be done using the following command:
```shell
sudo vim /etc/default/grub
```
* Inside grub configuration file, insert the next text: `GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_pstate=disable processor.max_cstate=1 intel_idle.max_cstate=0 idle=poll"`
![alt text](https://github.com/aikonbrasil/OAI/blob/master/documents/images/0_grub_configuration.png "grub configuration")

* Run the next command to update grub configuration 
```shell
sudo update-grub
```
* Open the file `blacklist.conf` using the next command
 ```shell
sudo vim /etc/modprobe.d/blacklist.conf
```
append `blacklist intel_powerclamp` text to the end of the file (blacklist.conf).
![alt text](https://github.com/aikonbrasil/OAI/blob/master/documents/images/1_blacklist_config.png "Blacklist Configuration")
* Reboot the operative system and perform some changes in the BIOS: disable hyperthreading, CPU frequency control, C-States, P-States and any other power management as well.
* Install i7z utility to check the cpu
 ```shell
sudo apt-get install i7z
sudo i7z
```
![alt text](https://github.com/aikonbrasil/OAI/blob/master/documents/images/2_Max_Performance_CPU.png "CPU High performance")


#### Disable CPU Frequency scaling
* Install cpufrequtils using the next command in Linux:
```shell
sudo apt-get install cpufrequtils
```
* Then edit the following file (if it doesn't exist, create it) using the next command:
```shell
sudo vim /etc/default/cpufrequtils
```
* add the following line to it:`GOVERNOR="performance"`, finally Save and Exit.
* Now you need to disable ondemand daemon, otherwise after you reboot the settings will be overwriten. For this purpose you should run the next command:
```shell
sudo update-rc.d ondemand disable
sudo /etc/init.d/cpufrequtils restart
```
* You can check your settings with following command. It will show a block of information for every core your processor has. Just check if all of then are in perfomance mode, and at the maximum speed of your processor.
```shell
cpufreq-info
```
### Installing 4.7.x kernel from pre-compiled debian package   
* Follow the next commands:
```shell
git clone https://gitlab.eurecom.fr/oai/linux-4.7.x.git
cd linux-4.7.x
sudo dpkg -i linux-headers-4.7.7-oaiepc_4.7.7-oaiepc-10.00.Custom_amd64.deb linux-image-4.7.7-oaiepc_4.7.7-oaiepc-10.00.Custom_amd64.deb
```
After performed previous commands, reset the pc and choose "Advanced options for Ubuntu" to boot from OAI custom kernel.

***

### Step 1

* Specify FQDN for EPC (Step 2 in [OAI_ref](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/HowToConnectCOTSUEwithOAIeNBNew)).
A fully qualified domain name (FQDN) needs to be set for the EPC (MME_GW), before we use
the automated script to build EPC and HSS all at once. An example is as follows. Assume the
hostname is "nano". You may check it in /etc/hostname.

`$ cat /etc/hostname`

`nano`

Then fill the FQDN in `/etc/hosts` as follows:

`$ cat /etc/hosts`

`127.0.0.1    localhost` 

`127.0.1.1    nano.openair4G.eur   nano`

`127.0.1.1    hss.openair4G.eur    hss`

`nano@nano:$ hostname`

`nano`

`nano@nano:$ hostname -f`

`nano.openair4G.eur`

Do not proceed further if the output of hostname looks something else!!! You can use any other hostname other than nano but you must make sure realm/hostname are set correctly before you proceed further

"nano.openair4G.eur" is a sample FQDN, where "nano" is your hostname, and "openair4G.eur" is your realm. You can replace "openair4G.eur" with other combination.

**If you change the hostname or /etc/hosts, you might need to reboot the computer for hostname settings to take effect!!!**

***

### Step 2
* Check out the Trunk. First, we will download source codes from the link below as an example. See [GetSources](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/GetSources). It is assumed that you have following directory: `openair-cn` which is the location of openair-cn git repository. To checkout run the following command:

```shell
git clone https://gitlab.eurecom.fr/oai/openair-cn.git
```
* Enter to the directory `openair-cn` and run the next shell commands
```shell
cd openair-cn
git checkout develop 
git pull
```
* The next step is to install Dependencies for MME, HSS and SPGW:
```shell
cd scripts
./build_mme -i
./build_hss -i
./build_spgw -i
```
_#(Need to run only once every command to install missing packages)_

Detailed information of this step could be found in step 4 of [OAI_REF](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/HowToConnectCOTSUEwithOAIeNBNew)

***

### step 3

* Copy the EPC config files in /usr/local/etc/oai. 

`sudo mkdir -p /usr/local/etc/oai/freeDiameter`

* Pay attention to your openair-cn path.

`sudo cp openair-cn/etc/mme.conf /usr/local/etc/oai`

`sudo cp openair-cn/etc/hss.conf /usr/local/etc/oai`

`sudo cp openair-cn/etc/spgw.conf /usr/local/etc/oai`

`sudo cp openair-cn/etc/acl.conf /usr/local/etc/oai/freeDiameter`

`sudo cp openair-cn/etc/mme_fd.conf /usr/local/etc/oai/freeDiameter`

`sudo cp openair-cn/etc/hss_fd.conf /usr/local/etc/oai/freeDiameter`

Configure the next files considering examples described in [OAI_REF](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/HowToConnectCOTSUEwithOAIeNBNew) in section 1.2.1.2 

* MME configuration file (/usr/local/etc/oai/mme.conf):

* SPGW configuration file (/usr/local/etc/oai/spgw.conf):

* HSS freediameter configuration file (/usr/local/etc/oai/freeDiameter/hss_fd.conf):

* MME freediameter configuration file (/usr/local/etc/oai/freeDiameter/mme_fd.conf):

* HSS configuration file (/usr/local/etc/oai/hss.conf):


* Configuration of MME, HSS and SPGW

***

### Step 4 (EPC Configuration)

UE Configuration and User Registration on HSS Database using as a reference section 2 from [OAI_REF](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/HowToConnectCOTSUEwithOAIeNBNew). In this section, take care  setting information in: http://localhost/phpmyadmin/

*  In MME configuration file `/usr/local/etc/oai/mme.conf`: perform the following changes:
```shell
REALM = "openair4G.eur";

    S6A :
    {
        S6A_CONF                   = "/usr/local/etc/oai/freeDiameter/mme_fd.conf"; # YOUR MME freeDiameter config file path
        HSS_HOSTNAME               = "hss";                                         # THE HSS HOSTNAME
    };

GUMMEI_LIST = ( 
        {MCC="208" ; MNC="92"; MME_GID="4" ; MME_CODE="1"; }                   # YOUR GUMMEI CONFIG HERE
     );

TAI_LIST = (
{MCC="208" ; MNC="92";  TAC = "1"; }                              # YOUR PLMN CONFIG HERE
);

   NETWORK_INTERFACES :
    {
        # MME binded interface for S1-C or S1-MME  communication (S1AP), can be ethernet interface, virtual ethernet interface, we don't advise wireless interfaces
        MME_INTERFACE_NAME_FOR_S1_MME         = "eth0";                        # YOUR NETWORK CONFIG HERE
        MME_IPV4_ADDRESS_FOR_S1_MME           = "192.168.12.62/24";            # YOUR NETWORK CONFIG HERE

        # MME binded interface for S11 communication (GTPV2-C)
        MME_INTERFACE_NAME_FOR_S11_MME        = "lo";                          # YOUR NETWORK CONFIG HERE
        MME_IPV4_ADDRESS_FOR_S11_MME          = "127.0.11.1/8";                # YOUR NETWORK CONFIG HERE
        MME_PORT_FOR_S11_MME                  = 2123;                          # YOUR NETWORK CONFIG HERE
    };

S-GW :
{
    # S-GW binded interface for S11 communication (GTPV2-C), if none selected the ITTI message interface is used
    SGW_IPV4_ADDRESS_FOR_S11                = "127.0.11.2/8";            # YOUR NETWORK CONFIG HERE

};

```

### Step 5

run from .../openair-cn/scripts the next scripts for MME, HSS and SPGW, respectively 

`./run_mme`

`./run_hss`

`./run_spgw`


## eNodeB (LTE-RAN):
