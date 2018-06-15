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

***

### Step 4 (EPC Configuration)

Configure the next files considering examples described in [OAI_REF](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/HowToConnectCOTSUEwithOAIeNBNew) in section 1.2.2.2 

It is important to remember that We are assuming that the Ethernet interface that is being considered is `eth0`, this interface name could be different in your setup.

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
* In SPGW configuration file `/usr/local/etc/oai/spgw.conf`, perform the following changes:
```shell
S-GW :
{
    NETWORK_INTERFACES : 
    {
        # S-GW binded interface for S11 communication (GTPV2-C), if none selected the ITTI message interface is used
        SGW_INTERFACE_NAME_FOR_S11              = "lo";                        # YOUR NETWORK CONFIG HERE
        SGW_IPV4_ADDRESS_FOR_S11                = "127.0.11.2/8";              # YOUR NETWORK CONFIG HERE

        # S-GW binded interface for S1-U communication (GTPV1-U) can be ethernet interface, virtual ethernet interface, we don't advise wireless interfaces
        SGW_INTERFACE_NAME_FOR_S1U_S12_S4_UP    = "eth0";                       # YOUR NETWORK CONFIG HERE, USE "lo" if S-GW run on eNB host
        SGW_IPV4_ADDRESS_FOR_S1U_S12_S4_UP      = "192.168.12.62/24";           # YOUR NETWORK CONFIG HERE
        SGW_IPV4_PORT_FOR_S1U_S12_S4_UP         = 2152;                         # PREFER NOT CHANGE UNLESS YOU KNOW WHAT YOU ARE DOING

        # S-GW binded interface for S5 or S8 communication, not implemented, so leave it to none
        SGW_INTERFACE_NAME_FOR_S5_S8_UP         = "none";                       # DO NOT CHANGE (NOT IMPLEMENTED YET)
        SGW_IPV4_ADDRESS_FOR_S5_S8_UP           = "0.0.0.0/24";                 # DO NOT CHANGE (NOT IMPLEMENTED YET)
    };
...
}


P-GW =
{
    NETWORK_INTERFACES :
    {
        # P-GW binded interface for S5 or S8 communication, not implemented, so leave it to none
        PGW_INTERFACE_NAME_FOR_S5_S8          = "none";                         # DO NOT CHANGE (NOT IMPLEMENTED YET)
        PGW_IPV4_ADDRESS_FOR_S5_S8            = "0.0.0.0/24";                   # DO NOT CHANGE (NOT IMPLEMENTED YET)

        # P-GW binded interface for SGI (egress/ingress internet traffic)
        PGW_INTERFACE_NAME_FOR_SGI            = "eth0";                         # YOUR NETWORK CONFIG HERE
        PGW_MASQUERADE_SGI                    = "yes";                          # YOUR NETWORK CONFIG HERE
       UE_TCP_MSS_CLAMPING                   = "no";                           # STRING, {"yes", "no"}.

    };
...
   # DNS address communicated to UEs
    DEFAULT_DNS_IPV4_ADDRESS     = "192.168.106.12";                            # YOUR NETWORK CONFIG HERE
    DEFAULT_DNS_SEC_IPV4_ADDRESS = "192.168.12.100";                            # YOUR NETWORK CONFIG HERE

...
}
```
* In HSS freediameter configuration file `/usr/local/etc/oai/freeDiameter/hss_fd.conf`, perform the following changes:
```shell
Identity = "hss.openair4G.eur";
Realm = "openair4G.eur";
```
* In MME freediameter configuration file `/usr/local/etc/oai/freeDiameter/mme_fd.conf`, perform the following changes:
```shell
Identity = "nano.openair4G.eur";
Realm = "openair4G.eur";
ConnectPeer= "hss.openair4G.eur" { ConnectTo = "127.0.0.1"; No_SCTP ; No_IPv6; Prefer_TCP; No_TLS; port = 3868;  realm = "openair4G.eur";};
```
* In HSS configuration file `/usr/local/etc/oai/hss.conf`, perform the following changes:
```shell
MYSQL_user   = "root"; 
MYSQL_pass   = "linux"; #Put here the root password of mysql database that was provided during installation
OPERATOR_key = "1006020f0a478bf6b699f15c062e42b3"; # OP key for oai_db.sql, Must match to that of UE Sim card, OP_Key
```
* Note that PGW_IPV4_ADDRESS_FOR_SGI is the address used by EPC to access the (external) Internet.

### Step 5 (Running EPC)
For detail information of this step, check OAI official [info](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/HowToConnectCOTSUEwithOAIeNBNew#131-running-enb-epc-and-hss-assuming-enb-epc-hss-are-on-different-machines)

* Install certificates
```shell
cd ~/openair-cn/SCRIPTS
./check_hss_s6a_certificate /usr/local/etc/oai/freeDiameter/ hss.openair4G.eur
./check_mme_s6a_certificate /usr/local/etc/oai/freeDiameter/ nano.openair4G.eur
```
* Compile & Run HSS (ALWAYS RUN HSS FIRST):
```shell
cd ~/openair-cn
cd SCRIPTS
./build_hss -c
./run_hss -i ~/openair-cn/SRC/OAI_HSS/db/oai_db.sql #Run only once to install database
./run_hss  #Run this for all subsequent runs
```
* Compile & Run MME:
```shell
cd ~/openair-cn/SCRIPTS
./build_mme -c
./run_mme
```
* Compile & Run SP-GW:
```shell
cd ~/openair-cn
cd SCRIPTS
./build_spgw -c
./run_spgw
```
After EPC is connected to HSS (you should see both enter STATE_OPEN from the terminal).

### Step 6:
UE Configuration in HSS
* UE Configuration and User Registration on HSS Database using as a reference section 2 from [OAI_REF](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/HowToConnectCOTSUEwithOAIeNBNew#2-ue-configuration-and-user-registration-on-hss-database). In this section, insert setting information in: http://localhost/phpmyadmin/
*Use Login and Password defined during phpmyadmin installation

```shell
# as for example
user: root
password: linux 
# The same password provided on the installation
```

* Open the database called `oai_db`

![alt text](https://github.com/aikonbrasil/OAI/blob/master/documents/images/3_oai_db.png "oai_db DataBase")

* Open the table called `apn` and add the next apn information (you should insert your custom info)
```shell
apn-name: oai.ipv4
pdn-type: IPv4
```
![alt text](https://github.com/aikonbrasil/OAI/blob/master/documents/images/4_table_APN.png "apn Table information")

* Open the table called `mmeidentity` and add your custom information
```shell
mmehost: nano.openair4G.eur
mmerealm:openair4G.eur
UE-Reachability: 0
```
![alt text](https://github.com/aikonbrasil/OAI/blob/master/documents/images/5_MMEidentity_table.png "mmeidentity Table information")

* Open the table called `pgw` and add network interface IP that is used to INTERNET connectivity.
![alt text](https://github.com/aikonbrasil/OAI/blob/master/documents/images/6_pgw_table.png "pgw Table")

* Open the table called `pdn` and add related information of UE and APN.
```shell
apn: oai.ipv4
pdn_type: IPv4
pgw_id: 3
users_imsi: XXXXXXXXX #Add your custom imsi information
```
![alt text](https://github.com/aikonbrasil/OAI/blob/master/documents/images/7_pdn_table.png "pdn Table")

* Add user information to table called `users`
```shell
imsi: XXXXXXXXXXXXX # Add your custom imsi information
msisdn: YYYYYYYYXXX # Add your custom msisdn information
imei: PPPPPPPPPPPP # Your IMEI custom information
mmeidentity_idmmeidentity: 3  # based on your MME configuration ID
key: HHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHH  # based on your own custom information
oPc: PPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPP  # based on your own custom information
```
![alt text](https://github.com/aikonbrasil/OAI/blob/master/documents/images/8_users_table.png "pdn Table")
Sometimes some issues were related in OPc information. Check OAI official information for this cases.

## eNodeB (LTE-RAN):
### Step_0: Installing custome Linux kernel Version
* Run the next command to install the custom Linux kernel for Ubuntu 16.04 Distribution

```shell
sudo apt-get install linux-image-4.8.0-41-lowlatency linux-headers-4.8.0-41-lowlatency
```
Note: use as a reference this official information from OAI Site `https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/HowToConnectCOTSUEwithOAIeNBNew#1-installation-and-configuration-of-oai-enb-epc-hss`.

### Step_1: Check out the Trunk and Compilation
* run the next command to get source code
```shell
git clone https://gitlab.eurecom.fr/oai/openairinterface5g.git
```
* Run Automated Build Script to install (generate binary file) for openairinterface5g.
```shell
cd ~/openairinterface5g
source oaienv
cd cmake_targets
./build_oai -I --eNB -x --install-system-files -w USRP       #for USRP
./build_oai -I  --eNB -x --install-system-files -w EXMIMO    #for EXMIMO
./build_oai -I  --eNB -x --install-system-files -w BLADERF   #for BladeRF
```
### Step_2: Configuration
* Make sure the networking parameters are properly specified in eNB and EPC configuration files. For eNB configuration file you should get some pre-configured files. In this case we are going to use as an example the USRP B210 configuration file that will operate in [Band 7](https://en.wikipedia.org/wiki/LTE_frequency_bands) in Transmission mode 1: `~/openairinterface5g/targets/PROJECTS/GENERIC-LTE-EPC/CONF/enb.band7.tm1.usrpb210.conf`
```shell
tracking_area_code  =  "1";
mobile_country_code =  "208";
mobile_network_code =  "92";


////////// MME parameters:
    mme_ip_address      = ( { ipv4       = "192.168.12.62";
                              ipv6       = "192:168:30::17";
                              active     = "yes";
                              preference = "ipv4";
                            }
                          );
    NETWORK_INTERFACES :
    {
        ENB_INTERFACE_NAME_FOR_S1_MME         = "eth0";
        ENB_IPV4_ADDRESS_FOR_S1_MME           = "192.168.12.82/24";

        ENB_INTERFACE_NAME_FOR_S1U            = "eth0";
        ENB_IPV4_ADDRESS_FOR_S1U              = "192.168.12.82/24";
        ENB_PORT_FOR_S1U                      = 2152; # Spec 2152
    };
```
where mme_ip_address is network interface's IP address of your EPC/HSS, and NETWORK_INTERFACE is your eNB related network interface information. Take care, in most of the cases the ENB_INTERFACE_NAME_FOR_S1_MME could be other name than "eth0".

### Step 3: Compile and Run eNB:

```shell
cd ~/openairinterface5g
source oaienv
./cmake_targets/build_oai -w USRP -x -c --eNB
cd cmake_targets/lte_build_oai/build
sudo -E ./lte-softmodem -O $OPENAIR_DIR/targets/PROJECTS/GENERIC-LTE-EPC/CONF/enb.band7.tm1.usrpb210.conf -d
sudo -E ./lte-softmodem -h #(to see help options)
```

kkkkkkfmanblold fernando fw3btdfr  q  maria luiza