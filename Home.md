Welcome to the zenoss-4.2.5-2108.el6.x86_64!
Download Java JRE from
https://www.java.com/en/download/manual.jsp#lin
` #  cd /tmp`

`# wget http://sdlc-esd.oracle.com/ESD6/JSCDL/jdk/8u144-b01/090f390dda5b47b9b721c7dfaa008135/jre-8u144-linux-x64.rpm?GroupName=JSC&FilePath=/ESD6/JSCDL/jdk/8u144-b01/090f390dda5b47b9b721c7dfaa008135/jre-8u144-linux-x64.rpm&BHost=javadl.sun.com&File=jre-8u144-linux-x64.rpm&AuthParam=1506868359_2b7b6e07586f37c34f354a373978e252&ext=.rpm`

`  # yum localinstall /tmp/jre-8u144-linux-x64.rpm `
`  #  java -version`
`  #  yum install openssh-clients wget vim-enhanced`

`[root@zentest /]# wget http://downloads.sourceforge.net/project/zenoss/zenoss-4.2/zenoss-4.2.5/zenoss_core-4.2.5-2108.el6.x86_64.rpm`
`--2017-10-01 09:57:20--  http://downloads.sourceforge.net/project/zenoss/zenoss-4.2/zenoss-4.2.5/zenoss_core-4.2.5-2108.el6.x86_64.rpm`
`Resolving downloads.sourceforge.net... 216.34.181.59`
`Connecting to downloads.sourceforge.net|216.34.181.59|:80... connected.`
`HTTP request sent, awaiting response... 302 Found`
`Location: https://netcologne.dl.sourceforge.net/project/zenoss/zenoss-4.2/zenoss-4.2.5/zenoss_core-4.2.5-2108.el6.x86_64.rpm [following]`
`--2017-10-01 09:57:20--  https://netcologne.dl.sourceforge.net/project/zenoss/zenoss-4.2/zenoss-4.2.5/zenoss_core-4.2.5-2108.el6.x86_64.rpm`
`Resolving netcologne.dl.sourceforge.net... 78.35.24.46, 2001:4dd0:1234:6::5f`
`Connecting to netcologne.dl.sourceforge.net|78.35.24.46|:443... connected.`
`HTTP request sent, awaiting response... 200 OK`
`Length: 123063789 (117M) [application/octet-stream]`
`Saving to: `zenoss_core-4.2.5-2108.el6.x86_64.rpm'`

`100%[=======================================================================================================================================================>] 123,063,789 59.6M/s   in 2.0s    `

`2017-10-01 09:57:22 (59.6 MB/s) - `zenoss_core-4.2.5-2108.el6.x86_64.rpm' saved [123063789/123063789]`


`[root@zentest /]# ls  zenoss_core-4.2.5-2108.el6.x86_64.rpm`


`  [root@zentest /]#  rpm -ivh http://deps.zenoss.com/yum/zenossdeps-4.2.x-1.el6.noarch.rpm`
`  [root@zentest /]# rpm -ivh http://dev.mysql.com/get/mysql-community-release-el6-5.noarch.rpm`

`  [root@zentest /]#  yum install mysql-community-server -y`
  
` [root@zentest /]#  /etc/init.d/mysqld start`
 
` [root@zentest /]# /etc/init.d/mysqld status`
 
`  [root@zentest /]# yum localinstall zenoss_core-4.2.5-2108.el6.x86_64.rpm -y`

`  [root@zentest /]# /etc/init.d/zenoss start`

`  [root@zentest /]# yum install net-snmp-utils net-snmp-devel -y`

`  [root@zentest /]# service snmpd start`

Add user SNMPV3
http://xmodulo.com/configure-snmpv3-ubuntu-centos-cisco.html


Create SNMPWalk for V3 Command 
============ 
snmpwalk -u ${device/zSnmpSecurityName} -X ${device/zSnmpPrivPassword} -A ${device/zSnmpAuthPassword} -a ${device/zSnmpAuthType} -x ${device/zSnmpPrivType} -l authnoPriv ${device/snmpwalkPrefix}${here/manageIp} -${device/zSnmpVer} -c${device/zSnmpCommunity}




https://www.zenoss.com/sites/default/files/zenoss-doc/6356/dox.platform/feature/snmp/snmp-v3-support.html


https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750x_3560x/software/release/12-2_53_se/configuration/guide/3750xscg/swsnmp.html

* Setup SNMP V3 on Zenoss
* Posted on July 31, 2015
* Before you start, make sure that you have SNMP V3 already setup on your device.  You can refer to this post if you need to set it up.

* Add the device to Zenoss, and then edit the devices Configuration Properties, you’ll need to configure the following settings.

* Zenoss setting name        Options
* zSnmpSecurityName          [user]
* zSnmpPrivType                   (AES or DES)
* zSnmpPrivPassword          PASSPHRASE
* zSnmpAuthType                  (MD5 or SHA)
* zSnmpAuthPassword         PASSPHRASE
* zSnmpVer                           v3

* After all the above changes are made, Zenoss should start graphing the device.

*  

* The chart below shows which snmpwalk options match which Zenoss Configuration Properties.

* snmpwalk     Zenoss Configuration     snmpd.conf
* -v                   zSnmpVers                        n/a
* -u                   zSnmpSecurityName        createUser [user]
* -x                   zSnmpPrivType                 (AES or DES)
* -X                  zSnmpPrivPassword         PASSPHRASE
* -a                  zSnmpAuthType                 (MD5 or SHA)
* -A                  zSnmpAuthPassword        PASSPHRASE

* You can refer to the Zenoss wiki for more info.

