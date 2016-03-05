[root@CentOS7 ~]# <b> date </b> <br>
Sat Mar  5 11:25:24 EST 2016

<br>
[root@CentOS7 ~]# <b> cat /etc/centos-release </b> <br>
CentOS Linux release 7.2.1511 (Core) 

<br>
[root@CentOS7 ~]# <b> uname -a </b> <br>
Linux CentOS7.mydomain 3.10.0-327.10.1.el7.x86_64 #1 SMP Tue Feb 16 17:03:50 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux

<br>
[root@CentOS7 ~]# <b> systemctl status firewalld </b> <br>
● firewalld.service - firewalld - dynamic firewall daemon <br>
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; vendor preset: enabled) <br>
   Active: <b><i> active (running) </i></b> since Sat 2016-03-05 11:35:12 EST; 9s ago <br>
 Main PID: 5465 (firewalld) <br>
   CGroup: /system.slice/firewalld.service <br>
           └─5465 /usr/bin/python -Es /usr/sbin/firewalld --nofork --nopid <br>

Mar 05 11:35:11 CentOS7.mydomain systemd[1]: Starting firewalld - dynamic firewall daemon... <br>
Mar 05 11:35:12 CentOS7.mydomain systemd[1]: Started firewalld - dynamic firewall daemon. <br>

<br><br>
[root@CentOS7 ~]# systemctl stop firewalld
<i> --- NO OUTPUT --- </i>

<br>
[root@CentOS7 ~]# systemctl disable firewalld
Removed symlink /etc/systemd/system/basic.target.wants/firewalld.service.
Removed symlink /etc/systemd/system/dbus-org.fedoraproject.FirewallD1.service.

<br><br>
[root@CentOS7 ~]# systemctl status firewalld
● firewalld.service - firewalld - dynamic firewall daemon
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; disabled; vendor preset: enabled)
   Active: inactive (dead)

Mar 05 11:35:11 casslaptop.localdomain systemd[1]: Starting firewalld - dynamic firewall daemon...
Mar 05 11:35:12 casslaptop.localdomain systemd[1]: Started firewalld - dynamic firewall daemon.
Mar 05 11:45:34 casslaptop.localdomain systemd[1]: Stopping firewalld - dynamic firewall daemon...
Mar 05 11:45:34 casslaptop.localdomain systemd[1]: Stopped firewalld - dynamic firewall daemon.

