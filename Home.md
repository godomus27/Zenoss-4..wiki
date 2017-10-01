Welcome to the zenoss-4.2.5-2108.el6.x86_64!

` #  cd /tmp`

   `# wget http://sdlc-esd.oracle.com/ESD6/JSCDL/jdk/8u144-b01/090f390dda5b47b9b721c7dfaa008135/jre-8u144-linux-x64.rpm?GroupName=JSC&FilePath=/ESD6/JSCDL/jdk/8u144-b01/090f390dda5b47b9b721c7dfaa008135/jre-8u144-linux-x64.rpm&BHost=javadl.sun.com&File=jre-8u144-linux-x64.rpm&AuthParam=1506868359_2b7b6e07586f37c34f354a373978e252&ext=.rpm`

`  # yum localinstall /tmp/jre-8u144-linux-x64.rpm `
`  #  java -version`
`  #  yum install openssh-clients wget vim-enhanced`
`  #  rpm -ivh http://deps.zenoss.com/yum/zenossdeps-4.2.x-1.el6.noarch.rpm`
`  #  rpm -ivh http://dev.mysql.com/get/mysql-community-release-el6-5.noarch.rpm`

`  #  yum install mysql-community-server -y`
  
` #  /etc/init.d/mysqld start`
 
` # /etc/init.d/mysqld status`
 
`  # yum localinstall zenoss_core-4.2.5-2108.el6.x86_64.rpm -y`

`  # /etc/init.d/zenoss start`

`  # yum install net-snmp-utils net-snmp-devel -y`

`  # service snmpd start`

