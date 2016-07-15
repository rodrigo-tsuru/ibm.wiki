rpm -ivh /stage/middleware/AIX/bash-4.2-3.aix6.1.ppc.rpm
rpm -ivh  /stage/middleware/AIX/linux_tools/wget-1.8.1-1.aix4.3.ppc.rpm


wget http://www.oss4aix.org/download/RPMS/wget/wget-1.16-1.aix5.1.ppc.rpm
wget http://www.oss4aix.org/download/RPMS/gettext/gettext-0.17-1.aix5.1.ppc.rpm
wget http://www.oss4aix.org/download/RPMS/info/info-4.13a-2.aix5.1.ppc.rpm
wget http://www.oss4aix.org/download/RPMS/libiconv/libiconv-1.14-2.aix5.1.ppc.rpm
wget http://www.oss4aix.org/download/RPMS/libidn/libidn-1.29-1.aix5.1.ppc.rpm
wget http://www.oss4aix.org/download/RPMS/openssl/openssl-1.0.1p-1.aix5.1.ppc.rpm
wget http://www.oss4aix.org/download/RPMS/pcre/pcre-8.35-1.aix5.1.ppc.rpm
wget http://www.oss4aix.org/download/RPMS/zlib/zlib-1.2.7-2.aix5.1.ppc.rpm
wget http://www.oss4aix.org/download/RPMS/bzip2/bzip2-1.0.6-1.aix5.1.ppc.rpm
wget http://www.oss4aix.org/download/RPMS/readline/readline-6.3-5.aix5.1.ppc.rpm

rpm -U gettext-0.17-1.aix5.1.ppc.rpm
rpm -U zlib-1.2.7-2.aix5.1.ppc.rpm
rm gettext-0.17-1.aix5.1.ppc.rpm
rm zlib-1.2.7-2.aix5.1.ppc.rpm
rpm -ivh *.rpm

chfs -a size=+10G /usr


DB2
-------
mkgroup id=999 db2iadm1
mkgroup id=998 db2fadm1
mkgroup id=997 dasadm1
mkuser id=1004 pgrp=db2iadm1 groups=db2iadm1 home=/home/db2inst1 db2inst1 
mkuser id=1003 pgrp=db2fadm1 groups=db2fadm1 home=/home/db2fenc1 db2fenc1 
mkuser id=1002 pgrp=dasadm1 groups=dasadm1 home=/home/dasusr1 dasusr1


WAS
-------
/etc/security/limits
wasusr: 
	stack = 32768
	stack_hard = 32768
	nofiles = 65536
	nofiles_hard = 65536
	nproc = 16384
	nproc_hard = 16384
	fsize = 6291453
	fsize_hard = 6291453