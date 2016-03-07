<hr>
[root@CentOS7 ~]# <b> date </b> <br>
Mon Mar  7 11:17:00 EST 2016
<br><br>
[root@CentOS7 ~]# <b> cat /etc/centos-release </b> <br>
CentOS Linux release 7.2.1511 (Core) 
<br><br>
[root@CentOS7 ~]# <b> uname -a </b> <br>
Linux CentOS7.mydomain 3.10.0-327.10.1.el7.x86_64 #1 SMP Tue Feb 16 17:03:50 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux

<hr>

[root@CentOS7 ~]# <b> sestatus </b> <br>
SELinux status:                 enabled <br>
SELinuxfs mount:                /sys/fs/selinux <br>
SELinux root directory:         /etc/selinux <br>
Loaded policy name:             targeted <br>
<b> Current mode:                   <i> enforcing </i> <br>
Mode from config file:          <i> enforcing </i> </b> <br>
Policy MLS status:              enabled <br>
Policy deny_unknown status:     allowed <br>
Max kernel policy version:      28 <br>

<hr>

Modify "/etc/selinux/config" and change "SELINUX=enforcing" to "SELINUX=disabled". <br><br>

[root@CentOS7 ~]#  <b> sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/selinux/config </b> <br><br>

[root@CentOS7 ~]#  <b> sestatus </b> <br>
SELinux status:                 enabled <br>
SELinuxfs mount:                /sys/fs/selinux <br>
SELinux root directory:         /etc/selinux <br>
Loaded policy name:             targeted <br>
Current mode:                   enforcing <br>
<b> Mode from config file:          <i> disabled </i> </b> <br>
Policy MLS status:              enabled <br>
Policy deny_unknown status:     allowed <br>
Max kernel policy version:      28 <br>

<hr>

Security-Enhanced Linux (SELinux) will be disabled after a system restart.

<hr>

[root@CentOS7 ~]#  <b> uptime </b> <br>
 11:50:43 <b> up 1 min </b>,  2 users,  load average: 2.31, 0.78, 0.28 <br>

[root@CentOS7 ~]#  <b> sestatus </b> <br>
SELinux status:                 <b><i> disabled <i></b>

<hr>
