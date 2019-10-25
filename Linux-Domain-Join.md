*  Each Linux system has their own local credentials (/etc/passwd and /etc/shadow), while Windows has both local accounts and centralized accounts in the form of active directory.
* Install realmd using "sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd"
* Make sure Windows and Linux are in same time zone
* To join domain use "realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
realm list"
* Check active directory users and computers to make sure that it has successfully joined the domain

