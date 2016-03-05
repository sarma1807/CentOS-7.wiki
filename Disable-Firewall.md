[root@CentOS7 ~]# <b> date </b> <br>
Sat Mar  5 11:25:24 EST 2016

[root@CentOS7 ~]# <b> cat /etc/centos-release </b> <br>
CentOS Linux release 7.2.1511 (Core) 

[root@CentOS7 ~]# <b> uname -a </b> <br>
Linux CentOS7.mydomain 3.10.0-327.10.1.el7.x86_64 #1 SMP Tue Feb 16 17:03:50 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux

[root@CentOS7 ~]# <b> systemctl status firewalld </b> <br>
<font color=green> ● </font> firewalld.service - firewalld - dynamic firewall daemon <br>
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; vendor preset: enabled) <br>
   Active: <font color=green> active (running) </font> since Sat 2016-03-05 11:35:12 EST; 9s ago <br>
 Main PID: 5465 (firewalld) <br>
   CGroup: /system.slice/firewalld.service <br>
           └─5465 /usr/bin/python -Es /usr/sbin/firewalld --nofork --nopid <br>

Mar 05 11:35:11 CentOS7.mydomain systemd[1]: Starting firewalld - dynamic firewall daemon... <br>
Mar 05 11:35:12 CentOS7.mydomain systemd[1]: Started firewalld - dynamic firewall daemon. <br>

